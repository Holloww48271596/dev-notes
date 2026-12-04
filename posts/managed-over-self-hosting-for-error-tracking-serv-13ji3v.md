# Managed Over Self Hosting for Error Tracking Service Stack Traces and Event Search

Managed collection reduces the infrastructure work a platform team takes on, while self hosting puts more of the reconstruction path under its control. TL;DR: choose managed error tracking for a marketplace agent loop only after it passes a reconstruction exercise with sanitized events; choose self hosting when required evidence handling cannot be demonstrated by the managed option and the team can staff the storage, search, and recovery work. A simple stack trace is the starting point. The selection criterion is whether an engineer can explain one failed operation across attempts, releases, latency, and recorded usage.

For an Express API running on Node.js, that means evaluating stack traces, error grouping, and event search together. A readable exception without the surrounding sequence may leave the on-call engineer unable to distinguish a single failed request from several attempts belonging to one marketplace operation. European deployment and GDPR questions belong in that same exercise, because evidence that cannot be retained or searched under the agreed handling rules cannot carry the investigation.

## How should an API team choose an error tracking service for event search?

Consider a proposed production exercise, not a report of an observed incident: a marketplace agent performs a lookup, makes a model call, retries an operation, and returns a failed result through the API. The exercise asks the responder to reconstruct the sequence from sanitized telemetry. Keep the expected sequence outside the tracking system so the evaluation has an independent answer; otherwise a polished interface can become its own proof that nothing was lost.

The invariant is modest: every event needed to explain the failed operation must remain attributable to that operation without turning customer content into the search key. Give the fixture one opaque operation identifier, two attempt identifiers, and a release identifier. These are proposed test inputs, not measured production volumes. Include a handled failure as well as the terminal exception, and record which evidence should remain available when their messages differ.

Count the attempts.

Don't trust silence.

That short instruction changes the evaluation. A grouping rule that collapses repeated exceptions can make the issue list easier to scan, yet the investigator still needs the individual attempts to explain elapsed time and usage. Conversely, a rule that splits every dynamic message may turn one underlying failure into many apparent problems. Ask the candidate system to show both the issue and the constituent events, then check the result against the fixture rather than rewarding whichever screen looks quieter.

## Reconstruct the sequence before judging the stack trace

Start with a stack-trace readability test using the same build and deployment process intended for production. Require enough release context to identify the code under investigation. Then change a dynamic message value without changing the underlying failure, and inspect grouping again. Finally, introduce a different failure at a nearby point in the loop. The acceptance question is whether the responder can separate those cases while still retrieving the original event. This is a test specification, not a promise that any particular service implements a specific grouping algorithm.

Search needs a similarly concrete assignment: find the failed operation by its opaque identifier, narrow to its release, recover both attempts, and explain what happened before the terminal exception. Repeat the assignment with a delayed event. A timestamp alone should not be the proposed ordering contract; the fixture should carry an explicit attempt number so the evaluator can check whether the displayed sequence is defensible. Do not infer an absent step from an empty search result until the collection and retention expectations have been checked.

Keep severity separate from business outcome. RFC 5424 defines syslog severity values from 0 through 7; that vocabulary provides a reference for systems using syslog, but it does not establish whether a marketplace operation satisfied its SLO. Define the operation outcome explicitly in the test contract and document any severity mapping at the collection boundary. A recovered attempt and a failed customer operation should not become indistinguishable just because both contain an exception.

The stack is evidence. It is not the sequence.

## Buy versus build through the reconstruction test

The preference is managed collection when it can prove the required reconstruction and data handling, because the platform roadmap must account for the operational work accepted with every owned subsystem. That preference has a hard boundary: if essential event detail, search access, or deletion behavior cannot be demonstrated, procurement has not answered the incident question. Self hosting is a defensible alternative only with an explicit operational owner and a recovery exercise. Control without staffing is an incomplete plan.

| Decision | Managed collection acceptance test | Self hosted acceptance test |
| --- | --- | --- |
| Stack traces and grouping | Recover the fixture events and distinguish the two failures | Demonstrate the same result after a deployment change |
| Event search | Retrieve attempts by operation and release within the team's investigation target | Meet that target while ingestion and search share finite capacity |
| Evidence handling | Document the agreed location, access, retention, export, and deletion behavior | Assign and test the people and mechanisms that enforce those behaviors |
| Incident readiness | Demonstrate retrieval during the agreed dependency failure exercise | Restore retained evidence and repeat the search exercise |
| Roadmap ownership | Name who handles collection changes and escalation | Budget ownership of upgrades, storage, search, and recovery |

This is a buy-versus-build table, not a product ranking.

Neither column earns a pass from a feature name. Attach evidence to each row and make a failed reconstruction a reason to stop the selection, even if the service has attractive dashboards or the self hosted prototype is easy to start. However, managed collection is not suitable when the required evidence cannot be exported under the team's handling rules; self hosting is not suitable when nobody owns recovery. The trade-off is operational responsibility versus dependence on an external collection boundary, and neither choice removes the need to test lost or delayed events. In the proposed fixture, deliberately withhold the first attempt until after the terminal event has arrived, search again, and ask the responder to identify what changed. Keep the original search result alongside the corrected reconstruction so the evaluation shows how uncertainty was resolved rather than merely presenting a final successful query. If the team cannot explain the difference, the event-search requirement remains unmet.

For Europe and GDPR basics, turn the review into specific questions for the team's privacy and legal owners: what data will be collected, for which purpose, who may access it, where it is processed, how long it is retained, and how deletion requests are handled. Request the relevant contractual and technical evidence. A European region label alone does not answer that questionnaire; the article is not making a legal compliance determination for either deployment model.

## Prevent the evidence gap at the collection boundary

Use a small, explicit event contract before adding an exporter. The Go example below is an acceptance-fixture helper for the telemetry boundary around the JavaScript service; it is not Express middleware or a complete tracking implementation. It validates the fields the reconstruction exercise depends on and deliberately excludes exception messages, request bodies, and customer identifiers. Deciding which stack frames and error details may be exported remains a separate review.

```go
package evidence

import (
    "errors"
    "time"
)

type Event struct {
    OperationID string
    Attempt     int
    Release     string
    Outcome     string
    Duration    time.Duration
    InputUnits  int64
    OutputUnits int64
    UsageKnown  bool
}

func (e Event) Validate() error {
    if e.OperationID == "" || e.Release == "" || e.Attempt < 1 {
        return errors.New("missing reconstruction context")
    }
    if e.Outcome != "succeeded" && e.Outcome != "failed" {
        return errors.New("invalid operation outcome")
    }
    if e.Duration < 0 || e.InputUnits < 0 || e.OutputUnits < 0 {
        return errors.New("negative measurement")
    }
    if !e.UsageKnown && (e.InputUnits != 0 || e.OutputUnits != 0) {
        return errors.New("usage values require known usage")
    }
    return nil
}
```

Unknown usage stays unknown; it must not silently become evidence of a free attempt. This contract deliberately stops short of calculating money. For a cost investigation, join recorded usage to the applicable accounting inputs and preserve the distinction between measured, estimated, and unavailable values. The reconstruction test should ask which attempts have usage evidence and which do not. No unit price is needed to establish whether that evidence survived.

The helper also has a narrow safety boundary: nonempty identifiers are not proof of sanitization. Generate opaque identifiers upstream, review the exported fields, and test the actual serializer. Do not copy arbitrary request headers into this contract. In the application integration, decide how invalid telemetry is counted and reported without letting the example's validation error accidentally replace the customer's operation result.

## Capacity and SLOs decide the remaining boundary

Plan for retries.

As an illustrative capacity exercise, 100 operations per second with two exported attempt events per operation means 200 attempt events per second before adding other telemetry; those numbers are planning inputs, not a benchmark. Estimate retained bytes from the serialized fixture, then repeat the calculation with the retry pattern expected during a dependency incident. Search latency during that exercise matters more to reconstruction than a quiet-period screenshot.

Keep high-cardinality operation identifiers in the proposed event-search contract rather than metric labels. The metric naming guidance listed below warns against labels with high cardinality, including unbounded identifiers, and recommends explicit base units. For the SLO view, propose duration measurements in seconds and bounded outcome dimensions, while keeping per-operation evidence available through the event path. A dashboard aggregate and a searchable event answer different questions.

Before deployment, make the reconstruction fixture part of release acceptance. During rollout, check that the new release's events can actually be retrieved. In the failure exercise, test collection interruption and recovery against an explicitly agreed loss budget; a successful request SLO does not by itself prove that diagnostic evidence survived. Assign someone to maintain this fixture as the loop changes, because a search contract that no longer matches the application is a recurring on-call tax.

The recommendation narrows for a short, single-attempt request whose failure can be explained entirely by one sanitized exception. A smaller event contract may be enough there. For a marketplace agent with retries and usage accounting, choose managed collection only when reconstruction and handling requirements pass together; choose self hosting when those requirements demand it and the operational capacity exists. Keep the failed-operation exercise as the decision record.

## References

The sources below support the metric-label and severity points. The fixture, event contract, capacity arithmetic, and selection criteria are proposed engineering methods, not reported measurements or claims about a commercial service.

## Sources

- Prometheus metric naming best practices: https://prometheus.io/docs/practices/naming/
- RFC 5424, The Syslog Protocol: https://datatracker.ietf.org/doc/html/rfc5424
