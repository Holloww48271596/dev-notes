# Node.js Poll Fan-Out — Sequence Numbers Expose Missed Updates for SaaS Teams

Fan-out throughput buys little if a session's live poll quietly displays an old tally. TL;DR: give each poll's committed result stream a sequence number, advance each viewer's cursor only with an applied update, and require replay or a consistent snapshot whenever continuity breaks. For a small B2B SaaS team building a realtime messages API in Node.js, the useful acceptance criterion is recoverable viewer state under load; a successful send is only an intermediate milestone.

## The incident to rehearse before opening the poll

Consider a production rehearsal, not a report of an observed outage: a session has 2,000 viewers, the poll is accepting answers, and a viewer has applied result revision 40. Its next received message carries revision 42. These numbers define a test fixture, not a measured workload or a claimed service limit. The API must make the missing revision visible to the application before it accepts 42 as the next incremental change.

Stop the reducer.

The invariant is narrower than “messages arrive in order”: for a given poll and stream generation, the displayed tally must correspond to a contiguous prefix of committed result revisions, or to a snapshot that explicitly replaces that prefix. A connection can carry an orderly sequence of messages while the application is missing state from an earlier connection, so a transport setting cannot stand in for the cursor contract. W3C's WebRTC specification defines data-channel ordering and partial-reliability controls; it does not define the poll's durable revision history or its snapshot boundary. That boundary belongs in the application design.

The awkward case is the last update. If revision 41 never arrives and there is no revision 42, a gap detector sees nothing. A proposed protocol therefore also needs an authoritative head revision, communicated during reconciliation and after poll closure, so a viewer can discover that its otherwise contiguous prefix is stale. Sequence numbers expose discontinuity; they do not establish freshness on their own.

## How should sequence numbers expose missed realtime updates in a live poll?

Define the stream as one tenant, one session, one poll, and one generation. Its sequence is a monotonically increasing, contiguous result revision allocated at the commit boundary. This is a proposed API contract: if revision allocation can leave holes after aborted writes, an absent number cannot reliably mean an absent result. Keep vote acceptance separate from result publication, and specify whether each committed revision represents one vote or an aggregate batch. The viewer must know which unit its cursor acknowledges.

For this design, each event replaces the complete two-option tally. An example event identifies poll “launch-window,” generation “session-a,” sequence 41, and counts of 26 and 15. Replacing a tally makes repeated application less hazardous than incrementing it, but accepting an older replacement could still move the screen backward. The reducer consequently treats an already applied revision as a duplicate and refuses a forward gap even when the payload looks complete. A fresh snapshot is a distinct protocol operation with its own consistency boundary.

Use a decimal string for the sequence in the proposed wire schema, with an explicit maximum and validation policy, so the Node.js service and other consumers share one representation rather than implicitly choosing numeric conversion rules. The Go example below begins after that validation. Its integer type is an internal implementation choice.

The cursor is application state.

Persist the accepted revision with the state it describes, or bootstrap both from a snapshot after restart; independently saving the cursor can advertise progress that the reconstructed tally does not possess. Likewise, tenant and poll authorization must apply to both replay and snapshot retrieval. Recovering the wrong stream faithfully is still the wrong result.

## Make fan-out admission depend on a recovery SLO

A useful proposed SLO is that an authorized viewer converges to the committed poll head within a chosen recovery deadline after connectivity returns. The deadline and the eligible viewer population need an explicit definition before this becomes a measurable commitment. Measure freshness while connected separately, and record a reconciliation failure instead of counting a socket reconnect as recovery. Neither target should be inferred from a transport's reliability label.

Capacity planning starts with delivery demand and recovery demand together. Under an illustrative assumption of 2,000 subscribed viewers and 4 tally revisions per second, the fan-out layer faces 8,000 intended recipient deliveries per second before retries or recovery traffic. Those are arithmetic inputs for a rehearsal, not benchmark results. Disconnecting half that fixture creates 1,000 potential recovery requests; test that burst while voting continues, because an idle replay test says little about the contention between live publication and convergence. Include payload size, replay window, snapshot generation work, and bounded per-viewer queues in the capacity model.

A slow viewer needs an explicit queue policy. If a queue reaches its configured bound, transition that viewer to reconciliation and record the reason; silently discarding an incremental event while continuing to advertise an uninterrupted stream violates the contract. A current-state poll may permit replacing pending intermediate tallies with a new snapshot, but that operation must carry an authoritative revision and must not be confused with ordinary delivery. An audit stream has a different requirement.

This is also where buy-versus-build becomes an on-call decision rather than a connection-count contest. The alternatives below are responsibility allocations to evaluate, not claims about a named service.

| Delivery arrangement | Team-owned recovery obligation | Evidence required before admission |
| --- | --- | --- |
| Buy a transport layer; own the result log | Define commit order, cursor persistence, replay, and snapshot consistency | Viewers converge during reconnect bursts while publication continues |
| Buy a delivery layer with a documented replay contract | Check scope, retention, authorization, and the behavior beyond retention | An expired cursor reaches a valid snapshot without claiming continuity |
| Build and operate delivery plus the log | Own connection queues, deployment draining, capacity, and recovery operations | The same convergence test passes through process replacement and queue saturation |

The trade-off is control over recovery semantics versus the engineering and on-call work required to preserve them. Compare retained history, operational staffing, and the effort to maintain the cursor contract during a future migration. Unit price alone cannot tell the team which pager responsibilities it is accepting.

## Put the continuity check before the tally mutation

The following Go reducer illustrates the consumer boundary for the proposed protocol, including consumers of a Node.js API. It is intentionally a state transition: a failure returns the original state, allowing the caller to reconcile before publishing another tally. The caller supplies an authorized, validated event and a state initialized from a consistent snapshot. Generation changes require a new snapshot; a larger sequence from a different generation is never progress.

```go
package poll

import "errors"

var (
    ErrSnapshot = errors.New("snapshot required")
    ErrGap = errors.New("result revision missing")
    ErrPayload = errors.New("invalid tally")
)

type State struct {
    Ready bool
    Poll, Generation string
    Seq uint64
    Counts [2]int64
}

type Event struct {
    Poll, Generation string
    Seq uint64
    Counts [2]int64
}

func Advance(s State, e Event) (State, error) {
    if !s.Ready || e.Poll != s.Poll || e.Generation != s.Generation {
        return s, ErrSnapshot
    }
    if e.Seq == 0 || e.Counts[0] < 0 || e.Counts[1] < 0 {
        return s, ErrPayload
    }
    if e.Seq <= s.Seq {
        return s, nil
    }
    // Subtract only after establishing that e.Seq is larger.
    if e.Seq-s.Seq != 1 {
        return s, ErrGap
    }
    s.Seq = e.Seq
    s.Counts = e.Counts
    return s, nil
}
```

On a gap, pause normal application for that viewer and request the missing revisions after its accepted cursor. If the cursor is outside the retained history, fetch a snapshot containing both the tally and its revision from the same consistent read. Establish a replay boundary around snapshot installation: subscribe with bounded buffering before the read, or use a server operation that binds snapshot creation to subsequent replay. A snapshot followed by an unrelated subscription leaves a race in which a newly committed result can fall between the two.

Do not hide that race behind retries.

Replay only the contiguous suffix after the installed snapshot, discard already represented revisions, and reconcile again if continuity cannot be established. Head checks cover the missing-tail case. The reducer does not implement network scheduling, authorization, or snapshot acquisition; those are explicit obligations of the surrounding recovery path, and treating this function as the entire protocol would leave the most expensive failure modes untested.

## Accept the deployment only when viewers converge

Test the proposed contract with deliberate interleavings: deliver 42 before 41, repeat 41, omit the final revision, expire the replay cursor, and commit another tally during snapshot installation. Then replace a delivery process while the poll is active. The assertion is the accepted tally and cursor, with no mutation on a detected gap; counting callbacks or waiting an arbitrary interval does not establish convergence. Also test a new generation whose sequence starts below the old cursor.

Observe the distance between each sampled viewer cursor and its authoritative head, the time spent reconciling, queue-bound transitions, and snapshot fallbacks. Interpret revision distance alongside elapsed time because the revision rate can vary. Gate rollout on the recovery SLO under the planned fan-out and reconnect burst, then increase admission only when that evidence supports it.

This advice has limits. A disposable presence indicator may tolerate losing intermediate state, while an audit requirement may demand retaining every accepted vote independently of the display stream. A poll that needs only its final result can use a final authoritative read instead of continuous incremental recovery. Choose those semantics explicitly. For a live poll that promises current results during a session, contiguous application plus bounded reconciliation is the delivery guarantee to design, test, and staff.

## Sources

### References

- W3C, WebRTC 1.0, particularly RTCDataChannel ordering, reliability configuration, and buffering semantics: https://www.w3.org/TR/webrtc/

The sequence contract, workload numbers, SLO formulation, and reducer above are proposed design and test fixtures. The transport specification supplies the transport boundary; it does not certify this application protocol.
