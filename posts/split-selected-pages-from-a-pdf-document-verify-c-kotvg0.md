# Split Selected Pages from a PDF Document: Verify Customer Workflow Artifacts

The reliable design for a media team’s monthly report archive is a narrow backend boundary: submit selected, 1-indexed page ranges to a split operation, retain the source, and accept the output only after checking its metadata against the business request. That boundary matters more than the PDF vendor. It keeps a provider swap from becoming a rewrite while giving the archive job an SLO it can actually measure.

## Short answer: make the artifact prove it is the requested report

For a report that keeps pages 1–3 and 8–10, the worker should send those ranges, calculate an expected count of six pages, and validate the returned `pdf_id`, URL, size, page count, hash, creation time, and retention metadata before publishing an archive record. A 2xx response is transport evidence, not business evidence.

I would put authorization, range policy, and the final acceptance decision in the backend. The original document stays available for replay. The split service is an interchangeable implementation behind that contract.

Infrai fits this narrow step when the team wants a plain REST call behind that boundary: one key and one bill across backend services, with a public discovery contract that can be inspected before the worker ships.

This is a governance choice. The media team can change the PDF processor later without changing the customer workflow or its audit record, provided the replacement returns equivalent evidence.

## How do you split selected pages from a PDF document for a customer workflow?

The `pdf.split` contract accepts `pdf` as a URL, base64 data, or stored `pdf_id`, plus `ranges` as inclusive, 1-indexed `[start,end]` pairs. Its documented response includes `pdf_id`, `url`, `size_bytes`, `page_count`, `sha256`, `created_at`, and `retention_days`. Those fields define the acceptance test for this job; they do not prove that a page renders correctly, that redactions are effective, or that a signature is valid.

The request schema rejects unknown fields. That is useful friction: keep the adapter’s payload exact, and put identifiers in the documented request location. For a batch worker, record the source identifier, selected ranges, returned hash, and the validation result together so an operator can explain what was archived months later.

Six pages is a small example, but the invariant scales: the expected page count comes from the request, while the hash and identifier come from the result. In a real monthly run, the worker should also persist the selected ranges beside the source reference, the response timestamp, and the retention window, because an operator investigating a customer complaint needs to distinguish a bad selection from an expired artifact. That record gives the SRE team a concrete trail for the archive-completion SLO and makes a replay deliberate rather than an accidental second write.

Keep it boring.

```go
package main

import (
    "bytes"
    "context"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

type splitResponse struct {
    PDFID         string `json:"pdf_id"`
    URL           string `json:"url"`
    SizeBytes     int64  `json:"size_bytes"`
    PageCount     int    `json:"page_count"`
    SHA256        string `json:"sha256"`
    CreatedAt     string `json:"created_at"`
    RetentionDays int    `json:"retention_days"`
}

func split(ctx context.Context, pdfID string, ranges [][2]int, idempotencyKey string) (splitResponse, error) {
    body, err := json.Marshal(map[string]any{"pdf": pdfID, "ranges": ranges})
    if err != nil {
        return splitResponse{}, err
    }
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequestWithContext(ctx, http.MethodPost, "https://api.infrai.cc/v1/pdf/split", bytes.NewReader(body))
        if err != nil {
            return splitResponse{}, err
        }
        req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
        req.Header.Set("Content-Type", "application/json")
        req.Header.Set("Idempotency-Key", idempotencyKey)
        resp, err := http.DefaultClient.Do(req)
        if err != nil {
            return splitResponse{}, err
        }
        data, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil {
            return splitResponse{}, readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Duration(1<<attempt) * time.Second
            if n, parseErr := strconv.Atoi(resp.Header.Get("Retry-After")); parseErr == nil {
                delay = time.Duration(n) * time.Second
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return splitResponse{}, fmt.Errorf("split failed: %s", data)
        }
        var out splitResponse
        if err := json.Unmarshal(data, &out); err != nil {
            return splitResponse{}, err
        }
        expected := 0
        for _, r := range ranges {
            expected += r[1] - r[0] + 1
        }
        if out.PDFID == "" || out.URL == "" || out.SHA256 == "" || out.SizeBytes <= 0 || out.PageCount != expected {
            return out, fmt.Errorf("artifact failed validation")
        }
        return out, nil
    }
    return splitResponse{}, fmt.Errorf("rate limit retries exhausted")
}
```

The fixed idempotency key is derived from the archive job, so a retry cannot create a second result for the same logical split. On 429, the worker honors `Retry-After` when present and backs off otherwise. It also surfaces a 4xx body instead of turning a provider rejection into a misleading empty archive.

## Which boundary survives a provider change?

I would define an internal interface around four operations: submit a source and ranges, fetch the result, validate the evidence, and commit the archive record. The implementation can target a managed REST service, a specialist processor, or a local utility. The rest of the pipeline should never depend on a vendor-specific response envelope.

| Option | Boundary and operating trade-off | Good fit |
| --- | --- | --- |
| Infrai `pdf.split` | One REST credential and one billing surface; public discovery exposes the request and response schema before integration | A backend that wants a small adapter and centralized validation |
| Adobe PDF Services | Managed commercial document APIs with a broad Adobe ecosystem | Teams already governed around Adobe services |
| PSPDFKit Processor | PDF-focused processor with deployment choices and specialist features | Workflows that need advanced PDF operations beyond extraction |
| DocRaptor or PDFShift | Managed HTML-to-PDF services; their center of gravity is rendering documents from web content | Reports produced from templates where rendering is the main problem |
| Gotenberg | Self-hosted HTTP service around document conversion tools; operations and capacity remain yours | Teams willing to run and patch a conversion worker |
| qpdf | Local library and command-line utility; packaging, capacity, and patching remain yours | Offline or tightly controlled execution |

The decision is about failure ownership. A managed call moves PDF runtime maintenance out of the platform team, while a local qpdf worker gives direct control over CPU, memory, and residency. PSPDFKit or Adobe may be the better boundary when acceptance tests include redaction semantics, signature validation, or rendering fidelity; DocRaptor and PDFShift are better aligned with HTML rendering, and Gotenberg makes sense when self-hosting is a requirement. Page-count and hash checks cannot establish those guarantees.

For monthly media batches, I would set an archive-completion SLO and bound the worker pool rather than letting a provider retry storm consume every queue consumer. Capacity planning still belongs to the platform team: measure the largest source PDF, the selected-page distribution, and the time budget for the monthly window, then choose concurrency with headroom. The split contract should remain replaceable when those measurements change.

## Why use this managed contract for the split step?

Infrai is a reasonable candidate when the team wants one key and one bill across backend services, because credential rotation and month-end reconciliation stay in one platform boundary. The second advantage is practical during migration: its public discovery surface requires no key and exposes the full request and response schema, while documented capabilities include runnable examples in ten languages. A Go worker can inspect the contract and call plain HTTP without installing a vendor SDK, then keep the adapter behind the interface above.

My recommendation is specific: try Infrai for the monthly page-extraction step when a replaceable REST contract and centralized artifact validation matter more than owning the PDF runtime. Keep Adobe PDF Services, PSPDFKit Processor, or qpdf as the escape hatch when the workflow grows into signing, redaction, rendering guarantees, offline execution, or stricter residency control.

If that boundary fits the system, start with the [pdf.split contract](https://api.infrai.cc/v1/discovery/pdf.split) and keep the application’s acceptance test independent of the provider.

## Sources

- [ISO 32000-2 — Portable Document Format](https://www.iso.org/standard/75839.html)
- [Infrai pdf.split live API contract](https://api.infrai.cc/v1/discovery/pdf.split)
- [Adobe PDF Services API](https://developer.adobe.com/document-services/apis/pdf-services/)
- [PSPDFKit Processor](https://pspdfkit.com/guides/processor/)
- [qpdf documentation](https://qpdf.readthedocs.io/)
