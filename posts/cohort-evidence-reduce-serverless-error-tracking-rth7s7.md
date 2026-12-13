# Cohort Evidence: Reduce Serverless Error Tracking API Polling Noise with Pagination

Serverless error tracking API polling needs comparable observation coverage before its failure counts mean anything in an experiment across customer support tenants. A timeout after collecting the control cohort but halfway through the treatment cohort leaves the comparison incomplete, however reassuring the partial dashboard looks.

**Short answer:** For long error tracking API queries, reduce the time window, paginate within a deadline, and checkpoint only completed coverage. Alert separately on collection failures and application failures. Keep both cohorts on the same completed interval; if collection falls behind, report incomplete evidence instead of declaring the experiment healthy. This applies to a Node.js serverless caller too; the Go example below expresses the collection contract independently of the caller's runtime.

Consider a design exercise, rather than a production incident report: a support platform is comparing a proposed routing change across two tenant cohorts. Give the collector a hypothetical 60-second execution allowance and reserve 10 seconds for checkpointing and shutdown. These are planning inputs, not measured service limits. The collector finishes one cohort's pages, then exhausts its allowance while reading the other. Publishing both results together would convert a collection boundary into an apparent experiment effect.

Coverage comes first.

The lesson is an invariant: a published cohort comparison must describe the same completed observation interval, and the system must preserve the distinction between zero observed failures and an unfinished query. Smaller windows are useful only if their completion state survives the invocation.

## How can serverless error tracking API polling hide cohort failures?

Start the investigation with the collector's evidence: requested interval, cohort, completed page count, completion status, and age of the last completed interval. Treat a timeout as a failed observation attempt. Don't turn the partial count into zero, and don't let the next scheduled run silently start after the unfinished interval. Those two shortcuts can produce a quiet alert stream precisely when the collection path needs attention.

Incomplete means unknown.

There are two questions to answer. Did the support workflow fail? Did the observer collect enough evidence to answer that question? They deserve separate signals, since an operational page about a broken collector should not masquerade as proof that the experiment harmed customers.

RFC 5424 defines syslog severity values from 0 through 7, including Error at 3 and Warning at 4. Those labels describe message severity; they do not establish an experiment's failure-rate denominator or prove that every page of a query was retrieved. If severity enters the comparison, define the mapping to a support workflow failure explicitly and use it consistently across cohorts. A warning count can be a diagnostic input without becoming a failed customer interaction.

For the proposed experiment, define the outcome before comparing it: for example, eligible support interactions that end in the selected failure state, divided by eligible interactions in the same cohort and observation interval. This is a measurement design, not an assertion about an existing dataset. A raw error count alone cannot distinguish a noisier implementation from a cohort handling more interactions. Nor does matching collection coverage establish statistical significance; experiment assignment and uncertainty still need their own analysis.

## Make completion the publication boundary

Use bounded intervals with an explicit start and end, then specify how the source interprets those boundaries. A half-open interval is a useful contract when the API supports it. Where it does not, define overlap and deduplication behavior before scheduling retries. Stable source event identifiers are preferable for that purpose when available; a cursor should not be assumed to identify an event.

Within an interval, read pages until the adapter reports completion. A nonempty next cursor means work remains. If the execution deadline arrives first, leave the interval incomplete and retry or resume according to the source's documented cursor semantics. Persisting a cursor is safe only when its validity, query binding, and lifetime support resumption; otherwise restart the same bounded interval with idempotent staging. Never invent pagination parameters to fit an attractive collector design.

The publication boundary belongs after durable staging. Once both cohorts have completed the same interval, publish their comparison and advance its completed watermark. A crash after staging but before publication should allow the same work to be replayed without double counting. A crash after publication should not erase the evidence that the interval completed. These are requirements for the storage transaction and retry contract, not guarantees supplied by the loop below. To make the failure concrete, extend the hypothetical support experiment: suppose staging contains 12 control failures and 6 treatment failures, but treatment still has an unread page. The displayed counts do not establish an improvement. Even if another system supplies complete interaction denominators, the treatment numerator remains unfinished; the publisher must wait for that page or mark this comparison incomplete. Retrying must preserve the 6 staged outcomes without counting them twice, and completing control must not let its watermark pull treatment past the missing evidence.

That boundary matters more than a fast first page.

Late-arriving events require another policy. Choose a delay before finalizing intervals, or define how later revisions update an already published comparison. The appropriate delay needs evidence about arrival lag; no universal waiting period follows from the two standards cited here. Record revisions so that an alert can be explained against the data available when it fired.

## Prevent partial results from becoming a successful run

The following Go code is a proposed adapter boundary, not a client for a particular service. The reader must honor cancellation, translate the source's pagination semantics, and return an error for a failed request. The store must stage retries idempotently and commit an interval atomically. Its completion method marks collection coverage; a separate publisher still checks that both cohorts are ready.

```go
package collection

import (
    "context"
    "fmt"
    "time"
)

type Window struct {
    Start time.Time
    End   time.Time
}

type Event struct {
    ID string
}

type Page struct {
    Events []Event
    Next   string
}

type Reader interface {
    Read(context.Context, string, Window, string) (Page, error)
}

type Store interface {
    Stage(context.Context, string, Window, []Event) error
    Complete(context.Context, string, Window) error
}

func Collect(ctx context.Context, r Reader, s Store,
    cohort string, w Window, maxPages int) error {
    if !w.Start.Before(w.End) || maxPages < 1 {
        return fmt.Errorf("invalid collection bounds")
    }
    cursor := ""
    seen := make(map[string]bool)
    for n := 0; n < maxPages; n++ {
        if err := ctx.Err(); err != nil {
            return err
        }
        page, err := r.Read(ctx, cohort, w, cursor)
        if err != nil {
            return fmt.Errorf("read page: %w", err)
        }
        if err := s.Stage(ctx, cohort, w, page.Events); err != nil {
            return fmt.Errorf("stage page: %w", err)
        }
        if page.Next == "" {
            return s.Complete(ctx, cohort, w)
        }
        if seen[page.Next] {
            return fmt.Errorf("pagination cursor repeated")
        }
        seen[page.Next] = true
        cursor = page.Next
    }
    return fmt.Errorf("page budget exhausted; interval incomplete")
}
```

Pass a context whose deadline leaves room for the invocation's final bookkeeping, and bound the adapter's page size as well as its page count. The loop deliberately returns an error when its budget runs out. A successful response containing an unfinished page sequence would defeat the completion contract. Page retries belong under the same deadline, with a bounded retry policy that respects the source's documented retry instructions.

Test the transitions that could create false confidence: cancellation after staging a page, a repeated cursor, an error committing completion, and a retry after publication. The expected result is durable, explainable coverage without duplicate outcomes. Before deployment, run the revised collector without driving customer-facing experiment decisions, compare its coverage with the existing path, and make publication a separate rollout step.

## Budget for catch-up, then compare buying with building

Shrinking an interval can reduce work per invocation while increasing the number of invocations needed to catch up. It is a scheduling decision with a backlog attached. Estimate pages per interval from observed source behavior, include a deliberately conservative page-latency allowance, and reserve capacity for retries and recovery. For the hypothetical 60-second allowance with a 10-second reserve, only 50 seconds remain for the collection path; a design that budgets all 60 seconds for requests has already spent its shutdown margin.

Measure completed observation time per unit of wall-clock time. Recovery requires that rate to exceed the rate at which new observation time arrives. If the collector can only keep pace with fresh work, a backlog has no planned path to disappear. Tenant skew also matters: the busiest cohort should drive the capacity review, while concurrency limits should keep catch-up traffic within the source's documented constraints.

Set an SLO for observation freshness separately from the support workflow's SLO. Choose its threshold from the experiment's decision horizon and the team's response capacity, then alert on sustained freshness violations and incomplete coverage. Keep request duration and page counts as diagnostic signals. They explain why evidence is stale; they do not replace the customer outcome.

The buy-versus-build decision should preserve this contract:

| Approach | Evidence required before adoption | Operational trade-off |
| --- | --- | --- |
| Managed collection | Documented completion, replay, export, and lag behavior | Evaluate external limits and support dependency alongside reduced internal ownership |
| Team-operated collector | Tested staging, cancellation, replay, and publication boundaries | Assign on-call ownership and capacity for maintaining the collection path |
| Scheduled export with later analysis | Verified coverage and an acceptable delivery delay | Accept slower decisions in exchange for a collection schedule decoupled from interactive queries |

This is an ownership comparison, not a ranking. Count recurring maintenance, incident response, and the effort to leave the chosen approach in the roadmap discussion; none of those obligations disappears because a dashboard renders quickly.

## When smaller polling windows are the wrong next move

If the source cannot support reliable bounded queries or replay, reducing the window does not establish completeness. If source ingestion lag dominates the decision delay, making requests more frequent may add work without producing fresher evidence. Investigate the limiting boundary before changing the schedule. An export or durable event delivery path is an alternative to evaluate only where the source actually supports one.

Privacy requirements also constrain replay. GDPR Article 17 establishes a right to erasure under specified conditions and includes exceptions; it is not a universal instruction to retain or delete every observability record on the same schedule. For customer support data, define the applicable retention and erasure policy for staged events, deduplication state, and derived records before keeping a long recovery history. Avoid collecting message bodies merely to count outcomes.

The decision rule remains concrete: compare the experiment only across completed, matching intervals with defined outcomes and denominators. If coverage is incomplete, mark the result incomplete and route the collection problem to its owner. Tune polling windows and pagination around that evidence requirement. A quieter chart is not enough.

## Sources

References for severity semantics and erasure requirements follow. The collector, budgets, and cohort workflow above are proposed engineering designs, not benchmark results or requirements imposed by these sources.

- RFC 5424, The Syslog Protocol, including severity values: https://datatracker.ietf.org/doc/html/rfc5424
- GDPR Article 17, Right to erasure, including conditions and exceptions: https://gdpr-info.eu/art-17-gdpr/
