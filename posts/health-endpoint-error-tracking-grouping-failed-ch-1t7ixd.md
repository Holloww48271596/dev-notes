# Health Endpoint Error Tracking: Grouping Failed Checks Before Pricing Flag Expansion

Expanding a pricing flag can make a health-check incident look like evidence against the new rule, even when the checker never reached the application. TL;DR: group failed checks by a stable transport or response classification, then compare flag cohorts within the same probe location and target. Attribute monitoring work separately from application work. A DNS failure doesn't establish that the pricing rule ran, and a timeout alone cannot tell you where execution stopped.

For a developer-tools platform rolling out a new pricing rule, this distinction determines whether the next action is to pause expansion, investigate the probe path, or inspect application behavior. The useful question is whether the evidence supports that action. An impressive error count doesn't answer it.

## How should error tracking attribute failed health endpoint checks during a rollout?

Consider a hypothetical production decision, bounded to one health endpoint and two flag cohorts: control and candidate. Both cohorts are checked from two probe locations. These are example dimensions, not incident measurements. My decision rule would be to hold expansion while examining which checks reached the service; I wouldn't treat the cohort label as proof that a new pricing calculation caused the failure.

That pause has a cost. It delays learning about the rule. Expanding through an unexplained signal, however, makes the eventual comparison harder because both the traffic mix and the observation conditions have changed. Keep the comparison window and deployment revision attached to the evidence, and preserve the difference between the cohort assigned by the rollout controller and the rule actually evaluated by the application. A failed lookup can carry the intended cohort as probe metadata. It cannot carry an observed rule evaluation from a request that never arrived.

Keep that distinction explicit.

The invariant is narrow: an observation can support attribution only for the execution it actually establishes. A transport failure establishes a failed probe attempt. A response establishes that some HTTP participant answered. An application event tied to the request can establish that a pricing rule was evaluated. None of those observations, on its own, proves the new rule caused an incident.

This is also an SLO boundary. Define the availability objective and its measurement point before using probe errors as rollout gates; a health endpoint can be useful evidence about reachability without exercising the pricing calculation that matters to customers. Pair the reachability signal with a controlled application check when the rollout decision requires evidence about rule behavior. Don't silently turn a checker success rate into a pricing-correctness SLO.

## Preserve the failure layer before grouping the errors

For Node.js fetch checks, separate a rejected request from an HTTP response that fails the health contract. The fetch documentation describes checking response status; a completed fetch doesn't imply an acceptable application status. In the rejected-request path, retain the error name and any available cause code rather than grouping every event under the outer message. Runtime and library behavior can affect the available detail, so the collector should accept missing fields without inventing a network diagnosis.

Use a small classification vocabulary. A recognized timeout signal becomes `timeout`; `ECONNREFUSED` becomes `connection_refused`; and recognized lookup failures such as `ENOTFOUND` or `EAI_AGAIN` become `dns`. Keep the original code as evidence, because a temporary lookup failure and a missing name can call for different investigations even when they belong to the same top-level group. Node.js documents its system error codes in the errors reference.

Unknown stays unknown.

A timeout reports that a deadline or timeout condition was reached. It doesn't establish whether DNS, connection establishment, response waiting, or another operation consumed that budget. Record a phase only when instrumentation supplies one. Likewise, connection refusal should not be translated into an application exception, and a DNS category should not be relabeled as a failed pricing calculation just because the rollout annotation is nearby. The concrete trap is an error search that merges everything containing the word “fetch,” hiding the distinction between an endpoint response and an attempt that never obtained one.

Prefer a stable group key consisting of target identifier, probe location, and failure category. Keep cohort, deployment revision, timestamp, response status, and original cause code as searchable event fields. In this design, cohort is a comparison dimension rather than part of the primary group identity, so the same failure can be inspected across control and candidate without splitting its history every time the flag changes.

## Make the preventative path reject unsupported attribution

The following Go example is a proposed event-normalization boundary, not a replacement for the Node.js checker. Its input is the collector's normalized event schema: the checker adapter supplies the observed cause code, explicit timeout signal, and whether a response arrived. This keeps runtime-specific error inspection outside the grouping policy. The example deliberately treats response receipt as stronger evidence than a stray transport label and never infers rule execution from cohort membership.

```go
package attribution

import "strings"

type ProbeEvent struct {
    TargetID        string
    ProbeLocation   string
    Cohort          string
    CauseCode       string
    TimedOut        bool
    ResponseSeen    bool
    HealthAccepted  bool
    RuleEvaluated   bool
}

type GroupKey struct {
    TargetID      string
    ProbeLocation string
    Category      string
}

func Classify(e ProbeEvent) string {
    if e.ResponseSeen {
        if e.HealthAccepted {
            return "ok"
        }
        return "health_response_failed"
    }
    if e.TimedOut {
        return "timeout"
    }
    switch strings.ToUpper(e.CauseCode) {
    case "ECONNREFUSED":
        return "connection_refused"
    case "ENOTFOUND", "EAI_AGAIN":
        return "dns"
    default:
        return "unknown"
    }
}

func Normalize(e ProbeEvent) (GroupKey, bool) {
    key := GroupKey{
        TargetID:      e.TargetID,
        ProbeLocation: e.ProbeLocation,
        Category:      Classify(e),
    }
    observedRuleExecution := e.ResponseSeen && e.RuleEvaluated
    return key, observedRuleExecution
}
```

Here, `ResponseSeen` means the checker obtained the response required by its measurement contract, and `HealthAccepted` is the result of validating that contract. A deadline before the required response completes must enter as a failed attempt. `RuleEvaluated` requires correlated application evidence; the adapter must never fill it from the flag's desired state. The returned boolean records evidence of execution, not evidence of causation.

Test that boundary before deployment. Useful cases include an unrecognized cause, a refused connection assigned to the candidate cohort, a lookup failure assigned to control, an explicit deadline, and a failed health response with observed rule execution. The assertion that matters is that changing only `Cohort` changes neither classification nor the execution-evidence result. Also test the adapter against the actual runtime's error objects, since a correct classifier cannot recover information an adapter discarded.

## Compare collection choices against the operational budget

Cost attribution starts with units of work. Count scheduled checks, attempts, retries, and retained failure events separately, then attach the responsible service and intended cohort where those dimensions are known. A retry is extra monitoring work. It isn't another independent customer request, and it should not inflate the evidence that the pricing rule executed. Application-side resource attribution needs its own observation.

For capacity planning, if there are N targets, L probe locations, and an interval of I seconds, the proposed baseline schedule generates N times L divided by I checks per second before retries. This is a planning model, not a benchmark. A hypothetical 60 targets checked from 2 locations every 30 seconds yields 4 scheduled checks per second. Deadline length, overlap policy, retry policy, and event retention determine what that schedule demands from the checker and its storage path. Plan the failure case as well as the healthy case: synchronized timeouts can keep work outstanding while the next interval starts. The timeout and retry discussion in the Builders' Library explains why retries need bounded budgets and why backoff and jitter matter. Apply those ideas to a probe scheduler before an incident makes it generate extra load against a service already struggling. Preserve attempt counts so that the rollout view can distinguish scheduled observations from retries. For this proposed design, record a scheduled-check identifier in the event store and associate retry attempts with it; that lets an investigator count logical checks and actual attempts separately without making the identifier a metric label. If storage pressure forces sampling, document which events were sampled and preserve aggregate denominators, because a search over retained failures alone cannot establish a cohort's failure rate. This is where an attribution design becomes a capacity decision: the team must choose which evidence remains complete when the failure stream grows.

| Collection choice | Attribution boundary to verify | Operational trade-off |
| --- | --- | --- |
| Buy a managed collection service | Can it preserve cause codes, probe location, and cohort fields in export? | Less collector operation to own, with schema and retention constraints to evaluate |
| Build and operate the collector | Can the team maintain adapters, searchable events, and retention controls? | More control over the evidence model, with storage capacity and on-call work to budget |
| Keep an internal normalizer with external storage | Does the normalization contract survive export and reingestion? | Control over grouping policy, with an additional interface and deployment to maintain |

These are evaluation questions, not claims about a particular offering. The buy-versus-build decision should include who gets paged when ingestion falls behind, how raw evidence can be exported, and whether the team can change grouping without rewriting historical records. Price alone doesn't settle any of those questions.

Keep metric labels bounded. The instrumentation guidance warns about cardinality; request identifiers, raw exception messages, and ever-changing rollout identifiers belong in searchable events rather than an unconstrained metric-label space. Even bounded dimensions multiply. Review the combination of target, location, category, and cohort before adding another label because a dashboard would be easier to filter.

## Search the comparison before deciding to expand

Start with a time window, target identifier, probe location, and category. For example, filter for category `dns` at location `probe-a`, then compare control and candidate attempts against their scheduled-check denominators. Those field values are illustrative. Search the retained cause codes next, and inspect the rollout and deployment timeline without treating temporal coincidence as causation. A larger cohort may produce more failed attempts simply because it received more checks.

For timeouts, inspect deadline settings, recorded phases where available, and checker concurrency before concluding that the application slowed down. For refused connections, investigate the target and connection path. For health-response failures, inspect the response contract and correlated application evidence. Expansion should depend on an explicit SLO-based decision rule, an adequate observation window, and enough evidence to distinguish a reachability problem from a pricing-rule problem. Choose those thresholds for the service; no universal percentage follows from an error taxonomy.

This approach has limits. A shared health endpoint that never evaluates the flag cannot establish candidate-rule correctness, and sparse candidate traffic may leave the comparison inconclusive. In either case, use a controlled application exercise that records actual rule evaluation before drawing a rollout conclusion. If the question is only external reachability, keep the decision at that boundary. The durable lesson is to match the rollout decision to observed execution and to attribute monitoring work where it occurred.

## References

The instrumentation guidance supports the cardinality discussion. The timeout and retry essay supports scheduler design. The runtime documentation supports response-status handling and the system error names used in the normalization example. The event schema, planning arithmetic, and rollout policy above are proposed engineering designs, not reported production results.

## Sources

- https://prometheus.io/docs/practices/instrumentation/
- https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- https://nodejs.org/api/errors.html
- https://nodejs.org/en/learn/getting-started/fetch
