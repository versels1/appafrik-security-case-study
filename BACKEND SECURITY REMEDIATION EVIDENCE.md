# Backend Security Remediation Evidence
## Removal of Privileged LiveKit Egress Inspection Endpoint

### 1. Overview

This evidence documents the removal of a temporary Firebase callable function named `inspectPublicLivePreviewEgress` from the AppAfrik backend.

The function provided an authenticated caller access to privileged LiveKit egress inspection functionality using server-side LiveKit credentials. Authentication alone was not an appropriate authorization boundary for this administrative capability.

### 2. Security Concern

The endpoint represented an overly broad backend capability because a signed-in user could invoke a privileged egress inspection operation without the specific authorization controls appropriate for that operation.

The security concern was the exposure of privileged media-infrastructure inspection functionality through a general callable endpoint.

### 3. Remediation

The remediation included:

- Removing the `inspectPublicLivePreviewEgress` implementation from the active LiveKit backend source.
- Removing the corresponding client-side invocation from the Flutter application.
- Deleting the deployed Firebase callable function from the `us-central1` region.
- Retaining the LiveKit credentials in server-side backend workflows rather than exposing them to the client.

### 4. Verification Evidence

The following checks were performed:

**Active source inspection**

A search for `inspectPublicLivePreviewEgress` in:

- `functions_livekit/index.js`
- `lib/main.dart`

returned no matches.

**Deployed function inventory**

The Firebase function inventory for project `appafrik-2026` did not list `inspectPublicLivePreviewEgress`.

**Review of retained egress operations**

The remaining `listEgress()` calls were reviewed in context:

- `startPublicLivePreview` is an authenticated callable that checks whether the requesting user's UID matches the LIVE session's `hostId` before starting the preview workflow.
- `cleanupPublicLivePreviewTask` is an `onTaskDispatched` backend task that handles cleanup of ended Public LIVE previews. It checks the LIVE status and cleanup lease ownership before proceeding.

These retained operations serve preview lifecycle management. They are distinct from the removed general-purpose inspection endpoint.

### 5. Security Impact

The removal reduces unnecessary exposure of privileged LiveKit egress inspection functionality through the application's callable API.

The retained preview workflows continue to perform their intended backend operations with server-side credentials and their respective authorization or task-processing controls.

### 6. Scope and Limitations

This evidence documents source-level review and a deployed Firebase function inventory check.

It does not represent a full penetration test, independent security audit, or proof that every possible authorization path in the wider application is secure.

The review was limited to the named endpoint, the relevant active source files, the deployed function inventory, and the remaining egress operations inspected.

### 7. Conclusion

The temporary `inspectPublicLivePreviewEgress` callable was removed from the active Flutter and backend source files and was absent from the deployed Firebase function inventory reviewed for project `appafrik-2026`.

The remaining egress operations were identified as host-authorized preview startup and backend-dispatched cleanup workflows, rather than the removed inspection endpoint.
