# Workspace #26: interoperable MCP OAuth

The backend owns client registration, redirects, metadata validation, and
token issuance. The Web app carries the authorization request through login
without modifying the accepted values. The existing HTTP consent request
already carries PKCE and the OIDC nonce, and the native gRPC path forwards the
existing authorization query. No protobuf change is planned for the Web fix.

## Sequence

1. Preserve the supported OAuth request parameters at the Web login boundary.
   Test logged-out browser authorization with both an opaque client ID and a
   metadata-document URL. Verify that the consent API receives the original
   challenge, method, nonce, state, and exact client/callback binding.
2. Keep DCR renewal independent. Design optional trusted pins and support
   standards-compatible metadata clients without per-client provisioning.
   Bound metadata fetching and storage, restrict destinations to public HTTPS,
   validate exact callback and metadata identity, require S256 PKCE, and retain
   user consent, token binding, and revocation.
3. Stage both registration mechanisms. Verify metadata discovery, code
   exchange, rotation, and explicit rejection of invalid inputs. Test the
   browser sign-in round trip separately from native handoff. Do not advertise
   interoperable CIMD in production until at least two clients can complete the
   flow; preserve the existing DCR registration endpoint.

Track implementation in the owning repositories and reference
[workspace #26](https://github.com/whu-ham/ham-workspace/issues/26).
