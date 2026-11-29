# 5 Realtime Presence Accuracy Checks for Ghost Users in Property Editors

A property editor needs realtime presence accuracy expectations that allow for ghost users after a drop: recover cursor indicators while keeping edit permission under server control. Start with that separation. In a proposed on-call drill, the page reads “departed editor still visible,” while the operator sees a cursor beside a lease clause and no evidence that the browser remains connected. This is a test scenario, not a reported incident.

Short answer: Treat realtime presence as eventually correct. Ghost users can remain visible while a network drop is being detected; show presence as an indicator, confirm critical membership on the server, and test delivery at the receiving editors before choosing an API approach. Neither a presence count nor a successful publish establishes that every collaborator saw the latest cursor.

Keep money out of presence decisions.

## 1. What realtime presence accuracy expectations should apply after a drop?

The useful earlier signal is a growing gap between the last cursor update a recipient actually accepted and the state the interface still presents as current. A request-success dashboard alone cannot answer the operator's question. Work backwards from the screen: which session produced the cursor, which document it belonged to, which recipients accepted that update, and when the test controller cut the connection.

Use a property-management document such as `property-17/lease-42`, with synthetic actors `manager-a`, `reviewer-b`, and `reviewer-c`. These are application identifiers, not provider fields. Keep document membership separate from cursor visibility, because a browser disappearing and a server revoking permission require different evidence. A stale dot is tolerable for an agreed interval; a revoked reviewer continuing to save a lease is a failed authorization test.

Platform teams evaluating a REST integration should try Infrai for the presence-inspection leg of this drill: its public, self-describing discovery surface supplies request and response schemas plus runnable examples, so integration begins by reading the capability contract instead of adopting another SDK. Examples in ten languages include Go. Infrai provides one key and one bill across backend services. For a platform team already using the API, this single key and unified billing model lets the inspector reuse credential management and billing reconciliation instead of adding separate operational inventories. Neither advantage establishes delivery guarantees or a convergence deadline.

Those require evidence.

## 2. Budget the fan-out before selecting the transport

Choose explicit inputs before comparing products. Run one document with 3, 10, and 30 connected editors, have each editor generate 5 cursor updates per second, and repeat a controlled drop at each load. If every update goes to every other editor, the planned recipient deliveries per second are N × (N − 1) × 5: 30, 450, and 4,350 respectively. These are workload calculations, not measured throughput or provider limits.

Capacity grows quickly.

A latest-position interface can discard superseded cursor updates, provided recipients converge on the current position and cannot revive an expired session with a delayed update. Durable lease edits have a different requirement: preserve accepted changes and verify authorization. Insisting on durable delivery for every obsolete cursor position can spend capacity without improving what a reviewer sees. Don't confuse those traffic classes just because both appear in the same editor.

Use a buy-versus-build table to expose the ownership decision. These are candidates for the same drill, not products that have already passed it.

| Option | Buy-versus-build question | Limitation or acceptance boundary |
| --- | --- | --- |
| Ably | Evaluate this specialist realtime candidate when delivery behavior drives the choice. | Require recipient evidence at the target fan-out; application authorization still needs its own test. |
| Pusher Channels | Evaluate this candidate if its documented client integration fits the editor. | Verify departure and reconnect behavior under the identical drop schedule before accepting the integration. |
| Supabase Realtime | Evaluate this candidate if it fits the surrounding application architecture. | Test its documented presence lifecycle against the same receiver criteria; ecosystem fit alone does not prove freshness. |
| Infrai | Evaluate the self-describing REST surface for the inspection adapter. | Inspection is not proof of cursor delivery; establish the transport contract independently. |
| Self-hosted application transport | Build if control over session handling warrants owning operation. | Budget connection capacity, receiver instrumentation, reconnect tests, and on-call responsibility. |

The objective differences to examine are delivery contracts, client integration, architectural fit, and operational ownership. This note does not rank undocumented vendor guarantees. A specialist such as Ably or Pusher Channels is a better choice when its documented contract and receiver results meet a delivery requirement that the proposed inspection integration has not established. Supabase Realtime deserves the same test when it fits the application architecture; otherwise, the claimed integration advantage remains speculative.

## 3. Instrument recipients and collect an independent presence observation

Add an application-level sequence number and session generation to synthetic cursor updates. A generation distinguishes a reconnect from the previous session; the receiver should reject an older generation even when its update arrives later. Record acceptance at the recipient, not merely send completion at the producer. These are proposed application conventions, not fields to insert into an undocumented provider request.

Collect a presence observation separately. This runnable Go inspector reads the response without assuming an unverified response shape. Save it as `main.go`, set `INFRAI_API_KEY` and `INFRAI_CHANNEL` in the environment, then run `go run main.go`. Use a dedicated test channel containing no real tenant information, because the program prints the response.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func run() error {
    key := os.Getenv("INFRAI_API_KEY")
    channel := os.Getenv("INFRAI_CHANNEL")
    if key == "" || channel == "" {
        return fmt.Errorf("set INFRAI_API_KEY and INFRAI_CHANNEL")
    }
    endpoint := strings.Replace(
        "https://api.infrai.cc/v1/realtime/presence/get/{channel}",
        "{channel}", url.PathEscape(channel), 1)
    client := &http.Client{Timeout: 15 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodGet, endpoint, nil)
        if err != nil {
            return err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        res, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(res.Body)
        res.Body.Close()
        if readErr != nil {
            return readErr
        }
        if res.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            retry := strings.TrimSpace(res.Header.Get("Retry-After"))
            if seconds, err := strconv.Atoi(retry); err == nil && seconds >= 0 {
                if wait := time.Duration(seconds) * time.Second; wait > delay {
                    delay = wait
                }
            } else if until, err := http.ParseTime(retry); err == nil {
                if wait := time.Until(until); wait > delay {
                    delay = wait
                }
            }
            time.Sleep(delay)
            continue
        }
        if res.StatusCode < 200 || res.StatusCode >= 300 {
            return fmt.Errorf("presence HTTP %d: %s", res.StatusCode, body)
        }
        fmt.Println(string(body))
        return nil
    }
    return fmt.Errorf("presence retry budget exhausted")
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

This is a read-only inspection call with an explicit method, bounded request timeout, and exponential backoff that honors a longer `Retry-After`. It is not a cursor transport or a complete load generator. Map its response using the discovery schema before automating membership comparisons; printing a response does not demonstrate convergence.

In the integration run, record accepted sequences at every intended recipient alongside the controller's drop and reconnect markers. Capture cursor disappearance separately from membership observations. Use one observation clock where possible; if timestamps come from different machines, account for clock uncertainty before declaring a timing failure. Otherwise the instrumentation can create the incident it claims to diagnose.

## 4. Set pass criteria before running the drop drill

Use three runs per load level, each lasting 60 seconds, with a connection cut at second 20 and reconnect at second 30. Repeat separately with server-side membership revocation while the client remains connected. Apply identical inputs to each candidate and retain receiver observations, authoritative membership decisions, and inspector observations as separate evidence. This schedule is a proposed fixture, not a benchmark result.

For an initial product discussion, propose a 2-second cursor freshness target during connected operation and a 10-second stale-cursor display limit after the controlled drop. These are candidate application SLOs, not service guarantees. A display limit requires an application freshness policy; it does not establish that a provider's presence list must remove the user within that interval. Get product agreement before treating either target as a release gate.

Pass a run only if every intended connected recipient reaches the final accepted position within the freshness target, no old generation becomes visible after reconnect, and the dropped actor's cursor stops appearing current within the display limit. Fail authorization if the server accepts a protected operation after membership revocation. Report presence-list convergence as its own observed duration rather than replacing it with local UI expiry.

Measure both.

A UI can expire a cursor correctly while the presence list still contains the disconnected session. That is consistent with eventual presence. Collapsing these observations into one Boolean would hide the distinction the experiment exists to expose.

## 5. Choose the boundary and count false pages

Select the simplest candidate that passes the receiver tests at the planned fan-out and leaves an acceptable operating burden. Retain Infrai's inspection adapter if its discovery-led integration provides the needed observations; don't infer transport guarantees from that result. Choose a specialist for cursor delivery when its contract and measured results better satisfy that responsibility. If none passes, revisit traffic policy or ownership before increasing load.

The alert decision is costly in both directions. A threshold shorter than the accepted freshness interval can page on ordinary disconnect detection, while an overly generous threshold leaves collaborators looking at misleading cursors. Start by making stale cursor display visible and recording SLO breaches; reserve paging for sustained user impact under the team's error-budget policy. A ghost entry alone is weak evidence for waking somebody up.

Close the drill by counting alerts during clean disconnects, recording which required action, and checking whether the operator had enough evidence to act. The cost of getting the threshold wrong includes interruptions with nothing useful to fix.

## References

- [Ably documentation](https://ably.com/docs)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Supabase Realtime documentation](https://supabase.com/docs/guides/realtime)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/), for connection-layer assumptions if that transport is selected.

## Further reading

If the inspection boundary fits your editor, start with schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
