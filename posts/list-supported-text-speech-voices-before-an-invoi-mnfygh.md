# List Supported Text Speech Voices Before an Invoice Narrator Commit — 4 Operational Checks

**Short answer:** list supported text speech voices from a current catalog, run a small invoice probe, and save a narrator only when both checks pass. The catalog is a control-plane input; the rendered sample is a data-plane check. Keeping those paths separate prevents an unavailable voice from being stored as if it were a valid operational choice.

The customer-support scenario matters here. An agent hears an audio summary of a supplier invoice, then uses the transcript and fields to approve a payment exception. Latency affects whether that summary is useful during a call, while pronunciation and number handling affect whether the agent trusts it. I would set an SLO for catalog freshness and a separate one for synthesis latency instead of hiding both behind a single “voice works” flag.

## How should I list supported text speech voices before saving?

Before saving `voice_id`, require four pieces of evidence: the ID exists in the last successful catalog snapshot, its locale and gender metadata satisfy the product policy, a probe renders representative invoice text, and the provider response is still within the snapshot's validity window. A voice can be listed and still fail the job because a region, format, or quota differs between discovery and synthesis.

The save endpoint should persist the provider-neutral identity, the catalog revision, and the probe result hash. That gives support staff a useful audit trail when a narrator changes later. It also makes rollback mechanical: restore the previous tuple, invalidate only pending jobs, and keep already published audio immutable.

```go
type Voice struct {
    ID       string
    Locale   string
    Name     string
    Revision string
}

type NarratorChoice struct {
    VoiceID       string
    CatalogRev    string
    ProbeSHA256   string
}

func canCommit(v Voice, c NarratorChoice, currentRev string, probeOK bool) bool {
    return probeOK && v.ID == c.VoiceID && c.CatalogRev == currentRev
}
```

## Why does a catalog need a failure budget?

Voice discovery is a dependency with its own error budget. Refresh it on a schedule, keep the last known good snapshot, and mark its age. If the refresh misses two intervals, stop accepting new narrator choices rather than silently serving an empty list. Existing choices can continue through synthesis while their provider credentials and format remain valid. This policy trades some freshness for a predictable operator decision.

A practical snapshot record includes `fetched_at`, provider region, supported output formats, and a monotonically increasing revision. Do not infer support from a display name. Compare stable IDs and explicit locale fields, then run a probe containing currency, decimal, invoice number, and a supplier name with punctuation. Those tokens reveal more than a generic greeting.

## How do you balance quality against latency?

Measure the path users feel: catalog lookup, probe synthesis, and final audio generation. A 300 ms catalog response is irrelevant if the probe takes 8 seconds and blocks the save dialog; conversely, a fast voice that misreads `1,048.20` creates a support incident. I use a two-stage rule: return the catalog quickly, then gate commit on a bounded probe with a clear timeout and an explicit “needs review” state.

Provider APIs expose different catalogs and metadata. Amazon Polly, Google Cloud Text-to-Speech, and Azure Speech each publish voice lists, but their identifiers, locale naming, regional availability, and output options are not interchangeable. Treat those differences as adapters behind one internal schema. A managed service reduces on-call work; a self-hosted engine gives more control over deployment and acoustic tests. The choice belongs in a capacity and ownership review, not in the narrator picker. The limitation is clear: a catalog proves declared support, not that every supplier name sounds acceptable, so human review remains necessary for new locales.

| Decision signal | Operational response |
| --- | --- |
| Catalog revision is current and probe passes | Allow save |
| Catalog is stale but existing voice still synthesizes | Allow existing jobs; pause new choices |
| Probe times out or misreads invoice tokens | Keep choice pending; request another voice |
| Provider removes the ID | Roll back to the last approved tuple |

## Verification, rollback, and the limits of this method

Log the catalog revision, probe latency, locale, output format, and rejection reason, but redact invoice values from traces. Alert on probe failure rate and snapshot age, not on a single transient provider error. In load tests, size concurrency for the busiest support shift plus a retry reserve; a retry storm can consume the same quota needed for live calls. This method is deliberately conservative: it delays a save when a provider cannot prove support, so teams that need instant experimentation may prefer a manual draft state and accept more operator review.

For rollback, keep two approved narrator tuples and switch an atomic pointer. Re-render only unpublished summaries, then compare a small golden set containing amounts, dates, and names. The golden set is a quality check, not a benchmark claim; it tells you whether the change is safe for this invoice vocabulary.

One short rule helps during incidents: stale catalog, no new choice.

Keep it reversible.

**The save button should represent verified capability, not a name copied from a remote list.** That boundary keeps quality and latency visible to the team that owns the SLO, and it gives operators a reversible decision when a provider catalog changes.

## References

- https://platform.openai.com/docs/guides/batch
- https://docs.aws.amazon.com/polly/latest/dg/voicelist.html
- https://cloud.google.com/text-to-speech/docs/voices
- https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=tts
