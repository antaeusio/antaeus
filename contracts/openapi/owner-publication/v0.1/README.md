# Terms owner publication v0.1 candidate

`terms-cli.yaml` describes the console-host HTTP operations used by the browser
and CLI. `conformance.json` defines response assertions for a synthetic draft.
The consumer supplies synthetic owner identity, draft, verifier, and mailbox
setup. The owner routes must use the selected console origin, and the
`unmounted` case checks that the API host does not mount them. Mounted
responses must use `Cache-Control: no-store`. When `fields`
is present, compare the exact top-level JSON keys. The `reverification` case
adds an opaque console challenge to the stated fields. Resolve the operation
from the request method and path and check the request and response against
that operation's OpenAPI schemas, statuses and media types. Returned links
must use the configured console origin. An expected `problem` matches the
title and the exact type URI at `https://antaeus.io/problems/<title>`.
`retryAfter: true` requires an empty response with a delay of 1–30 seconds.
A numeric `retryAfter` requires the stated delay on the problem response.

Start with a private native Terms import with unassessed coverage. Begin a
handoff without credentials and poll before owner approval. Exercise the
denial cases using that handoff and an unapproved verifier, absent or stale
session, actual workspace key, test-signed OAuth access token, and foreign
Origin. Authorize as the current owner, save and review a public preview,
attest rights, and acknowledge the unassessed coverage. Verify one email to
the owner's verified primary address and confirm the CLI preview matches the
public preview and digest. Submit a different code before the valid code.
Replaying a live authorized commit must yield the identical receipt. A
consumed grant read from the verifier-only preview route returns a signed-in
status link, and owner recovery in a new verified console session retrieves
the same receipt. Verify the public artifact bytes match the saved preview.

Use separate attempts for expiration, revision changes, and cancellation.
An expired or cancelled code cannot create a release. A changed revision or
preview requires fresh review. A wrong request digest cannot consume a grant.
Exercise cancellation before and after email delivery using the handoff and
attempt routes, then confirm it cannot be reauthorized. Check that a different
workspace and an unlinked organization member cannot interfere with an active
owner attempt. Only a live token and verified primary address allow dispatch.
An intervening account update invalidates the grant even when the original
address is restored. Exercise a duplicate email request, an unconfirmed
delivery, and the handoff, request-size and upstream admission limits. Use
synthetic data and confirm rejected operations create no release or second send.

This candidate is pending release authorization. Consumers qualify against a
released version and record the artifact identities and conformance results.
