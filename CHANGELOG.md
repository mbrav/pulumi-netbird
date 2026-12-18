# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versions match the `v`-prefixed git tags.

## [0.6.5] - 2026-12-18

Tracks netbird v0.85.2. The provider resources and schema are unchanged. None of the upstream API changes touch types the provider manages.

### Changed

- Bumped `netbird` to `v0.85.2` from `v0.83.1`. Upstream added `pq_mlkem_mode`, `pq_mlkem_enabled` and `pq_mlkem_strict` to account settings, `user_email_mapping_enabled` to account settings, `stale_grace_minutes` and `stale_grace_new_peers` to EDR integrations, `server_vnc_allowed` to peer local flags, and VNC session keys to peer temporary access. The provider manages none of these.
- Bumped `pulumi-go-provider` to `v1.8.1` from `v1.8.0` and the Pulumi SDK to `v3.281.0` from `v3.277.0`.
- The Go example now uses SDK `v0.6.4`.

## [0.6.4] - 2026-11-18

Tracks netbird v0.83.1. The provider resources and schema are unchanged. The only upstream API change is in agent network access logs, and the provider does not manage those.

### Added

- The Go SDK now has a `<Resource>Exists` function for each resource, such as `resource.GroupExists`. It comes from the Pulumi `v3.277.0` code generator.

### Changed

- Bumped `netbird` to `v0.83.1` from `v0.82.0`. Upstream added `blocked_by`, `error_detail` and `error_source` to `AgentNetworkAccessLog`. These are read-only log fields with no matching provider resource.
- Bumped the Pulumi SDK to `v3.277.0` from `v3.273.0`.
- CI now lints with `golangci-lint` `v2.15.0` instead of `v2.14.0`.

## [0.6.3] - 2026-10-29

Tracks netbird v0.82.0. No resource or schema changes: the API changes in this release are in areas the provider does not manage.

### Changed

- Bumped `netbird` to `v0.82.0` from `v0.81.5`. Upstream added a `sync_interval` setting to EDR integrations ([#8299](https://github.com/netbirdio/netbird/pull/8299)) and made custom domain validation synchronous; the provider manages neither.
- Bumped the Pulumi SDK to `v3.273.0` from `v3.272.0`.

## [0.6.2] - 2026-10-27

Tracks netbird v0.81.5. Dependency-only release with no resource or schema changes.

### Changed

- Bumped `pulumi-go-provider` to `v1.8.0` from `v1.7.0` and the Pulumi SDK to `v3.272.0` from `v3.270.0`.
- The Go example now uses SDK `v0.6.1`.

## [0.6.1] - 2026-10-27

Tracks netbird v0.81.5. Dependency-only release: the management API is unchanged since v0.81.2, so there are no resource changes.

### Changed

- Bumped `netbird` to `v0.81.5` from `v0.81.2`. The upstream changes in v0.81.3–v0.81.5 are client, relay and SSH fixes ([#8254](https://github.com/netbirdio/netbird/pull/8254), [#8328](https://github.com/netbirdio/netbird/pull/8328), [#8368](https://github.com/netbirdio/netbird/pull/8368)).

## [0.6.0] - 2026-10-17

Tracks netbird v0.81.2. **Breaking:** the `IngressPeer` resource is gone, because the API behind it is.

### Removed

- **Breaking:** `netbird:resource:IngressPeer`. netbird v0.81.0 removed the entire Ingress Peer API — `IngressPeer`, `IngressPeerCreateRequest`, `IngressPeerUpdateRequest`, `IngressPortAllocation`, `AvailablePorts` and the `rest.Client.Ingress` accessor are all gone upstream ([#8062](https://github.com/netbirdio/netbird/pull/8062)), so the resource could no longer be compiled, let alone called. A program still declaring one must drop it and run `pulumi state delete` on the existing resource; there is no replacement endpoint to migrate to.

### Added

- `ReverseProxyService.targets[].accessAction` — the per-target HTTP access action added in netbird v0.81.0 ([#8114](https://github.com/netbirdio/netbird/pull/8114), [#8115](https://github.com/netbirdio/netbird/pull/8115), [#8116](https://github.com/netbirdio/netbird/pull/8116), [#8117](https://github.com/netbirdio/netbird/pull/8117)). New `ReverseProxyTargetAccessAction` enum: `inherit` (apply the service authentication configuration — the default), `bypass` (skip service authentication for this path prefix, exposing it publicly even when the service is authenticated) and `block` (deny the path outright). `Check` rejects it on non-HTTP services, which is the only mode the API supports it in. Documented at <https://docs.netbird.io/manage/reverse-proxy/authentication#per-target-access-actions>.
- `PostureCheck.checks.certificateCheck` — the Certificate posture check added in netbird v0.81.0 ([#7535](https://github.com/netbirdio/netbird/pull/7535), [#8052](https://github.com/netbirdio/netbird/pull/8052)). Takes `caCertificates`, the PEM-encoded CAs a peer's certificate must chain to. `Check` requires a non-empty list with no blank entries.
- `Peer.networkAddresses` — the per-interface `mac` / `netIp` list netbird v0.81.0 exposes on peers ([#6553](https://github.com/netbirdio/netbird/pull/6553)). Read-only: the peer reports it, so it is populated by `Read` and refresh and carried through `Update` untouched.

### Changed

- Bumped `netbird` to `v0.81.2` from `v0.80.0`.

### Fixed

- `accessAction` is compared through a nil-vs-`inherit` normalization, so a program that omits it does not diff forever against a server reporting the effective default — the perpetual-diff class of bug fixed for target `options` in 0.5.4 and the identity headers in 0.5.7. Pinned by `TestEqualReverseProxyTargetsNormalizesAccessAction`.
- `certificateCheck.caCertificates` is compared order-insensitively (`equalSlice`), so a server returning the CAs in a different order than declared does not plan an update on every preview. Pinned by `TestPostureCheckCertificateCheckNoDiffOnReorder`.

### Tests

- `provider/resource/reverseProxyService_test.go` — the `accessAction` nil/default/differing-value matrix.
- `provider/resource/peer_test.go` — `fromAPINetworkAddresses`, including that an absent list stays absent rather than becoming `[]`.
- `tests/posturecheck_test.go` — `certificateCheck` create/read round trip, the reorder no-diff case, and both `Check` validation failures.

## [0.5.12] - 2026-10-04

### Fixed

- `ReverseProxyDomain.Delete` now treats a 404 as success, like every other resource in this provider. It was the only `Delete` that returned the raw error, so a domain deleted outside Pulumi left a stack that could never be destroyed — `pulumi destroy` failed on the missing domain every time. Regression test: `TestReverseProxyDomainDeleteIsIdempotent`.

### Changed

- Bumped `netbird` to `v0.80.0`, `pulumi-go-provider` to `v1.7.0` (from `v1.5.0`) and `pulumi/sdk/v3` to `v3.267.0`, plus the usual dependency refresh across all modules.
- CI: `golangci-lint` container `v2.13.2` → `v2.14.0`.
- `ReverseProxyDomain.Delete` reports netbird v0.80.0's new 412 response with an actionable message. The API now refuses to delete a custom domain while the domain or any of its subdomains is still attached to a service — **including disabled services** — where it previously allowed it. The error names the cause and suggests referencing the domain from the services that use it (`domain: ${<domain>.domain}`) so Pulumi enforces the destroy order instead of racing. A 412 is deliberately *not* swallowed like a 404: pinned by `TestReverseProxyDomainDeleteInUseFails`.
- The mock NetBird API test server (`tests/mock`) routes `/api/reverse-proxies/*` and returns 404 on deleting an unknown ID rather than silently succeeding, so idempotent-destroy behaviour is actually exercised.

### Notes on netbird v0.80.0

- `shared/management/http/api/types.gen.go` is **byte-identical** to v0.79.0, and `shared/management/client/rest` is unchanged. The only API-surface change touching this provider is the documented 412 on `DELETE /api/reverse-proxies/domains/{domainId}` above.
- Everything else in the release is server-side or client-side: proxy rate limiting, the Agent Network cross-account gateway and proxy-cluster validation, IdP redirect hardening, store-by-table splits, and client/daemon fixes. None of it changes a request or response this provider sends.

### Notes on pulumi-go-provider v1.5.0 → v1.7.0

Regenerating `schema.json` against v1.7.0 produced **no change** beyond the version string, so the upgrade is schema-neutral. Behaviour the provider picks up for free:

- Secret annotations are now applied on `Read` (#583), which matches what the secret-preserving `Read` paths here already hand-rolled for `AgentNetworkProvider.apiKey`, `IdentityProvider.clientSecret` and friends.
- Enum values are validated at runtime (#587), so a bad `type`/`mode`/`role` is rejected by the framework rather than reaching the NetBird API.
- Provider config diffs on version no longer force a replacement (#593).
- Zero-valued value-typed optional fields are treated as unset (#580). This provider has four such fields — `Peer.sshEnabled`, `Peer.loginExpirationEnabled`, `Peer.inactivityExpirationEnabled` and `User.isServiceUser` — and the full test suite passes unchanged, but they are the place to look first if a `false` stops being sent.

## [0.5.11] - 2026-09-19

Documentation release. No resource behaviour changes; the only schema movement is added descriptions.

### Changed

- `README.md`: every resource, invoke function, component and nested type is now documented in its own collapsible `<details>` block — description, an inputs table (name, type, required, description, with secret and deprecated fields flagged), a read-only outputs table, and a YAML example. The 28 resources are grouped by area (networks and routing, peers/users/access control, DNS, reverse proxy, Agent Network, identity providers and SCIM), and the 42 object types and 18 enums they reference are documented in a new "Nested Types" section. Tables are generated from `schema.json`, so they cannot drift from the provider; examples come from [`examples/yaml/Pulumi.yaml`](examples/yaml/Pulumi.yaml) where it covers the resource, and every hand-written example was validated field-by-field against the schema.
- The feature list said "27 NetBird resource types"; the provider registers 28.

### Added

- Schema descriptions that were missing and showed up as gaps once the README was generated from the schema:
  - `netbird:component:NetworkBundle` and `netbird:component:DNSZoneBundle` had no type-level description at all.
  - `netbird:component:NetworkRouterSpec` now documents that at least one of `peer` or `peerGroups` must be set, which is what `NetworkRouter.Check` enforces.

## [0.5.10] - 2026-09-19

Dependency-maintenance release for netbird v0.79.0. No resource behaviour or schema changes.

### Changed

- Bumped `netbird` to `v0.79.0` and refreshed all other module dependencies.

### Notes

- netbird v0.79.0's only API-surface addition is the managed Agent Network gateway (`POST`/`GET /api/agent-network/managed-proxy`, types `AgentNetworkManagedProxy`, `AgentNetworkManagedProxyState`, `AgentNetworkManagedProxyConflict`). It is an account-level provisioning action rather than a declarative resource, so nothing is modelled yet. Existing types and the REST client are unchanged.
- The release's reverse-proxy tightening is server-side only, but it changes what the API accepts: a custom domain must be validated before a `ReverseProxyService` may use it or move to it, and custom domain registrations now expire after a 48-hour validation window. Both constraints are now documented on `ReverseProxyService.domain` and `ReverseProxyDomain.validated` in the schema, so they surface in the generated SDKs and registry docs rather than only as an API rejection at `pulumi up`.

## [0.5.9] - 2026-09-12

Dependency-maintenance release. No resource behaviour or schema changes — netbird v0.78.1 adds nothing this provider models.

### Changed

- Bumped `netbird` to `v0.78.1`, `pulumi-go-provider` to `v1.6.0`, `pulumi/sdk/v3` to `v3.262.0` and `testify` to `v1.12.1` across all modules; Go directive to `1.26.6`.
- CI: `golangci-lint` `v2.13.1` → `v2.13.2`, and `.golangci.yml`'s target Go version `1.24` → `1.26`.

## [0.5.8] - 2026-08-21

Re-release of 0.5.7, which shipped with a stale version stamp. **Use this release instead of 0.5.7**; it carries no resource behaviour changes of its own.

### Fixed

- Release metadata: 0.5.7 was tagged with `provider.Version` left at `"0.5.6"`, so the published plugin reported itself as `0.5.6`, the schema it serves declared `"version": "0.5.6"`, and the generated Go SDK tagged `sdk/v0.5.7` asked Pulumi for plugin `0.5.6` — a program installing plugin `0.5.7` and SDK `v0.5.7` ended up with a version-mismatched pair. `provider.Version`, `schema.json` and the generated SDK are all stamped `0.5.8` and verified to agree.

### Changed

- CI: `actions/checkout` `v6` → `v7` (ESM migration; it also blocks fork-PR checkout under `pull_request_target`/`workflow_run`, neither of which this pipeline uses).
- Lint compatibility with the pinned `golangci-lint` v2.13.1: it renamed `exhaustruct` to `exhaustruct_v5`, which silently voided all 46 `//nolint:exhaustruct` directives on the intentional zero-value `Args`/`State` returns. Every directive now names both linters, so it applies on either version. `isConflictErr` uses Go 1.26's `errors.AsType` instead of `errors.As`, per the new `modernize`/`errorsastype` analyzer.
- Install snippets in `README.md` and `docs/installation-configuration.md` reference `0.5.8`. The docs command in `docs/installation-configuration.md` had been stale at `0.3.8`.

## [0.5.7] - 2026-08-21

### Added

- Agent Network test coverage: `tests/agentnetwork_test.go` (provider lifecycle, identity-header round-trip, labeled and dedicated settings bootstrap, mutually-exclusive bootstrap validation) and the matching endpoints in the mock NetBird API test server (`tests/mock`) — nested `/api/agent-network/*` routing, provider shaping that seals `api_key` and always reports both identity headers, and the settings singleton with its bootstrap `POST`, echo-checked `PUT` and provider-guarded `DELETE`. `TestAgentNetworkProviderNoDiffWithoutIdentityHeaders` is the regression test for the perpetual diff below; it fails on 0.5.6.
- `tests/common_test.go` helpers `assertCheckFails` (asserts a `Check` failure reason) and `withProps` (copy-with-overrides for input maps).

### Changed

- **Breaking:** `AgentNetworkSettings` follows netbird v0.77.0's reshaped bootstrap contract. `cluster` and `subdomain` are gone, replaced by `proxyAddress` (allocate a labeled endpoint beneath a cluster address — the server assigns the label, and the endpoint becomes `<label>.<proxyAddress>`) and `endpoint` (claim a hostname verbatim as a self-addressed, dedicated endpoint); exactly one is required, both are immutable, and the new `dedicated` output reports which shape the account got. Bootstrap now goes through the dedicated `POST /api/agent-network/settings` rather than a `PUT` carrying `cluster`, and a create against an already-bootstrapped account reports the conflict with the `pulumi import` command to run instead. `Update` echoes the assigned `endpoint`/`proxyAddress` back unchanged, which the API now requires. `Delete` releases the endpoint through the new `DELETE` endpoint instead of being a no-op — the API refuses while any provider still exists, and re-bootstrapping allocates a new endpoint. Changing `proxyAddress`/`endpoint` therefore replaces the resource (delete-before-create), which is exactly the procedure the API documents. `accessLogRetentionDays` now defaults to `30` in `Check`, because the update endpoint takes a plain int where `0` means "keep indefinitely" — an omitted value would otherwise silently become "retain forever" on the next update.
- `AgentNetworkProvider.bootstrapCluster` is deprecated and ignored: netbird v0.77.0 removed `bootstrap_cluster` from the provider API, and gateway bootstrap moved to `AgentNetworkSettings`. The property is kept in the schema — carrying a deprecation message — so existing programs keep working instead of failing on an unknown property; it is no longer sent to the API.
- Bumped `netbird` to `v0.77.0`, `pulumi-go-provider` to `v1.5.0` and `pulumi/sdk/v3` to `v3.259.0` across all modules, and the Go directive to `1.26.0`.
- CI: `actions/cache` `v5` → `v6` and `actions/setup-go` `v6` → `v7` (both are ESM migrations with no input changes).

### Fixed

- `AgentNetworkProvider`: `identityHeaderUserId` and `identityHeaderGroups` no longer trigger a perpetual `Update` diff on every `pulumi up`/`preview`. The API declares both as non-pointer strings and always reports them on the wire — empty when unset — so state held a pointer to `""` while a program that never set them left the input `nil`, and `equalPtr` treated those as different forever. The update never converged either: the request field is `omitempty`, so a `nil` input was omitted and the server left its value untouched. Same class of bug as the 0.5.4 `ReverseProxyService` fix. Both headers now always travel explicitly — `""` for an unset input, which the API documents as "do not stamp" — so removing the field from a program actually clears the header, and `Diff` compares through the new `equalOptionalStr` (`nil` ≡ `""`).
- `AgentNetworkGuardrail` and `AgentNetworkPolicy`: `description` had the same perpetual diff and the same inability to be cleared, and is fixed the same way.
- `User`: `name` and `email` no longer propose a **replacement** on every preview when they are omitted from the program. Both are `UpdateReplace` and both are always returned by the API but cannot be changed by a request, so a `nil` input could never equal the returned value — this destroyed and recreated the user on every `pulumi up`. They are now compared with the new `equalServerAssignedPtr`, which accepts whatever the server reports while the input is unset and compares normally once it is set.
- `AzureIDP` and `GoogleIDP`: `syncInterval` no longer diffs forever when omitted, for the same reason — the server substitutes its own default, which a `nil` input could never match.

## [0.5.6] - 2026-08-07

### Added

- Agent Network (AI/LLM gateway) support, following netbird v0.76.2's new `/api/agent-network/*` API surface:
  - `AgentNetworkProvider` — upstream AI/LLM provider or gateway (OpenAI, Anthropic, Bedrock, LiteLLM, custom OpenAI-compatible, ...), with `apiKey` masked as a create-only-required secret (never returned by the API, preserved from configuration like `IdentityProvider.clientSecret`), optional per-model price overrides, and an optional `bootstrapCluster` for first-provider account bootstrap.
  - `AgentNetworkPolicy` — authorizes source groups to reach a set of providers, with optional attached guardrails and token/budget limits.
  - `AgentNetworkGuardrail` — reusable model-allowlist and prompt-capture checks attachable to policies.
  - `AgentNetworkBudgetRule` — account-level, limit-only budget rule bound to groups and/or users, applied as a min-wins ceiling across all policies.
  - `AgentNetworkSettings` — singleton per-account gateway settings (cluster bootstrap, log/prompt collection toggles, PII redaction, access-log retention), following the `DNSSettings` singleton pattern.
  - `getAgentNetworkCatalogProviders` invoke function — lists the catalog of supported upstream providers with their default models and pricing, for prefilling `AgentNetworkProvider.providerId`/`models`.

## [0.5.5] - 2026-07-12

### Added

- Regression tests for the `Group` peer-ordering fix (0.5.1), `User.Update` stale-status fix (0.5.3), and `ReverseProxyService` `targets[].options`/`auth` nil-vs-zero diff fix (0.5.4): `tests/user_test.go`, `tests/group_test.go` additions, and white-box `provider/resource/reverseProxyService_test.go` (`equalOptionalDeep`, `equalReverseProxyTargets`).
- Extended the mock NetBird API test server (`tests/mock`) with GET-list support, `users` default shaping (status flips to `blocked` when `isBlocked` is set), and `Group.Peers` conversion to the minimal-object shape the real API returns.

### Changed

- Bumped `pulumi-go-provider` to `v1.4.1` and `pulumi/sdk/v3`/`pulumi/pkg/v3` to `v3.256.0` across all modules.

## [0.5.4] - 2026-07-12

### Fixed

- `ReverseProxyService`: `targets[].options` and `auth` no longer trigger a perpetual `Update` diff on every `pulumi up`/`refresh`. The API always echoes back a full struct for these optional fields (all sub-fields nil/zero) even when nothing was configured, while a Pulumi program that never sets them leaves the field `nil` — a raw `reflect.DeepEqual` treated `nil` and an all-zero-fields struct as different forever. Added `equalOptionalDeep[T]`, which normalizes both sides to the zero value before comparing.

## [0.5.3] - 2026-07-12

### Added

- `Token` — personal access token (PAT) management, compound `userId/tokenId` import ID, plaintext token exposed as a create-only secret.
- `IngressPeer` — full CRUD for ingress peers, including read-only `ingressIp`, `region`, `connected`, and `availablePorts` outputs.
- `IdentityProvider` — self-hosted OIDC identity provider configuration (`clientSecret` marked secret), new `IdentityProviderType` enum (adfs, entra, google, microsoft, oidc, okta, pocketid, zitadel).
- `GoogleIDP`, `AzureIDP`, `OktaScimIDP`, `ScimIntegration` — IdP-sync and SCIM integrations (int64 API IDs). Secrets (`serviceAccountKey`, `clientSecret`, `authToken`) are masked by the API after creation, so `Read` preserves the previously known value instead of clearing it. New `AzureHost` enum (`microsoft.com`, `microsoft.us`).
- `getCountries` / `getCountryCities` invoke functions — list NetBird's built-in geo-location data, useful for `PostureCheck` geo rules.
- `getReverseProxyClusters` invoke function — lists reverse proxy clusters (list/delete-only in the API, so not modeled as a managed resource).
- `ReverseProxyService.status` retyped from a free string to a new `ReverseProxyServiceStatus` enum (active, certificate_failed, certificate_pending, error, pending, tunnel_not_created).
- `User.status` output (new `UserStatus` enum: active, blocked, invited).

### Fixed

- `GoogleIDP`/`AzureIDP`/`OktaScimIDP`/`ScimIntegration`: `enabled` now defaults to `true` in `Check` when left unset, matching the API's create-time default. Previously an unset `enabled` compared as `false` against the server's `true`, forcing a spurious `Update` on every `pulumi up` indefinitely.
- `IdentityProvider.Create` now returns an error instead of silently registering a resource with an empty ID if the API omits it in the response.
- `User.Update` now reads `status` from the API's update response instead of echoing the pre-update value, so blocking/unblocking a user reflects immediately instead of only after the next refresh.
- `SetupKeyType.Values()` generic parameter corrected from `[]infer.EnumValue[Type]` to `[]infer.EnumValue[SetupKeyType]` (schema output was already correct; this was a type-confusing internal mismatch).

## [0.5.2] - 2026-07-09

### Changed

- Simplified `equalPortRangePtr` (`policy.go`) to use `slices.Equal` for the element comparison instead of a hand-written index loop. Behaviour is unchanged (nil/empty still treated as equal, order still significant); no API surface change. Audited the other comparison helpers and confirmed `reflect.DeepEqual` is not a safe substitute for them — they intentionally treat nil and empty as equal and compare order-insensitively, both of which `DeepEqual` violates.

### Added

- `ReverseProxyService` now covers the full NetBird service API: per-target advanced `options` (custom headers, direct upstream, path rewrite, proxy protocol, request/session timeouts, skip TLS verify), connection-level `accessRestrictions` (allow/block CIDRs & countries, CrowdSec mode), and `auth` configuration (bearer/header/link/password/pin — `password` and `pin` are marked secret). Added the missing `cluster` target type and surfaced the read-only `terminated` and `portAutoAssigned` outputs.

## [0.5.1] - 2026-07-09

### Changed

- Reverted the v0.5.0 breaking change: `Group` again accepts optional `peers` and `resources` inputs, so group membership and resource associations can be managed directly from the `Group` resource.
- Bumped provider version from `0.5.0` to `0.5.1`.

### Fixed

- `Group` resource and peer lists are now written to state in a stable sorted order (resources by type then ID, peers alphabetically) from `Create`, `Update`, and `Read` alike. Previously only `Read` sorted resources while `Create`/`Update` stored them in raw API order, and `Update` never sorted peers — the nondeterministic NetBird API ordering produced spurious `resources`/`peers` diffs on every `pulumi refresh`/`preview`.
- Restored the `toAPIResourceList` and `equalResourcesPtr` helpers in `common.go` that back the restored inputs (order-insensitive resource comparison in `Diff`).

## [0.5.0] - 2026-06-26

### Changed

- **Breaking:** `Group` no longer accepts `peers` or `resources` as inputs. Group membership remains visible as read-only outputs, but should be managed from the resources that own the assignment to avoid drift and destroy-order failures.
- Bumped provider version from `0.4.1` to `0.5.0`.

### Fixed

- Pinned `github.com/pulumi/pulumi/pkg/v3` and `github.com/pulumi/pulumi/sdk/v3` to `v3.232.0` (down from `v3.248.0`). `pulumi-go-provider v1.3.2` is built against Pulumi `v3.232.0`, and `v3.248.0` changed the schema codegen `pkg.Provider` field from `schema.ResourceSpec` to `*schema.ResourceSpec`, which broke compilation of the go-provider dependency and surfaced as a `golangci-lint` typecheck error (`could not import .../infer`). Keep these two modules in lockstep with whatever `pulumi-go-provider` requires.
- Cleaned up lint fallout from the `Group` input change: added explicit `nil` `Peers`/`Resources` fields to the `nbapi.GroupRequest` and `GroupState` struct literals in `group.go` (`exhaustruct`), and removed the now-unused `toAPIResourceList` and `equalResourcesPtr` helpers from `common.go` (`unused`).

## [0.4.1] - 2026-06-08

### Added

- **Experimental components** (proof of concept) — two composite resources that bundle multiple related NetBird resources into a single Pulumi declaration. These are an exploration of the `pulumi-go-provider` component API; the interface may change without notice and they should not be relied upon in production.
  - **`netbird:component:NetworkBundle`** — declares a `Network`, a `NetworkRouter`, and one `NetworkResource` (subnet) per entry in `subnets[]` as a single unit. The `networkID` is wired automatically between all child resources. Inputs: `name`, `description?`, `router` (`enabled`, `masquerade`, `metric`, `peerGroups?`, `peer?`), `subnets[]` (`name`, `address`, `enabled`, `groupIDs`, `description?`). Outputs: `networkId`, `routerId`, `subnetIds[]`.
  - **`netbird:component:DNSZoneBundle`** — declares a `DNSZone` and one `DNSRecord` per entry in `records[]` as a single unit. The `zoneID` is wired automatically into each record. Inputs: `name`, `domain`, `enabled`, `enableSearchDomain`, `distributionGroups[]`, `records[]` (`name`, `type`, `content`, `ttl`). Outputs: `zoneId`, `recordIds[]`.
- **`provider/component/`** package with `networkBundle.go`, `dnsZoneBundle.go`, and `all.go`. Components are registered via `infer.Component` . Child resources use `var child pulumi.CustomResourceState` directly — no wrapper struct needed.

### Changed

- Bumped provider version from `0.4.0` to `0.4.1`.
- Regenerated Go SDK (`sdk/go/netbird/component/`) to expose `NewNetworkBundle` and `NewDNSZoneBundle` with typed `Args` and output structs.

## [0.4.0] - 2026-06-08

### Added

- **Invoke functions** (data sources) — 6 read-only provider functions that query live NetBird state without managing resources. Useful for cross-stack references and referencing objects that exist outside the current Pulumi program:
  - **`netbird:function:getPeers`** — list all peers in the account, with an optional `groupId` filter to return only peers belonging to a specific group. Returns `peers[]` with `peerId`, `name`, `ip`, `dnsLabel`, `connected`, `hostname`, and `groups[]`.
  - **`netbird:function:lookupGroup`** — look up a group by `name`. Returns `groupId`, `peersCount`, `resourcesCount`, `peers[]`, and `resources[]`. Useful for referencing groups not managed by Pulumi (e.g. the built-in "All" group).
  - **`netbird:function:lookupPeer`** — look up a peer by `name`. Returns `peerId`, `ip`, `dnsLabel`, `connected`, `hostname`, `os`, and `groups[]`. Peers cannot be created via the API, so this is the standard way to resolve a peer ID from its hostname.
  - **`netbird:function:lookupRoute`** — look up the first route whose `network` CIDR matches the input. Returns `routeId`, `description`, `network`, `domains[]`, `enabled`, `masquerade`, `metric`, `peer`, `peerGroups[]`, and `groups[]`.
  - **`netbird:function:lookupSetupKey`** — look up a setup key by `name`. Returns `setupKeyId`, `type`, `state`, `revoked`, `ephemeral`, `usageLimit`, `autoGroups[]`, `expires`, and `lastUsed`.
  - **`netbird:function:lookupUser`** — look up a user by `email`. Returns `userId`, `name`, `email`, `role`, `isBlocked`, and `autoGroups[]`.
- **`provider/resource/all.go`** — `resource.All()` helper that returns all 16 registered resources as `[]infer.InferredResource`. `provider.go` now calls `WithResources(resource.All()...)`, keeping the registration list in one place.
- **`provider/function/all.go`** — `function.All()` helper that returns all 6 functions as `[]infer.InferredFunction`, used by `WithFunctions(function.All()...)` in `provider.go`.
- Function examples added to `examples/yaml/Pulumi.yaml`: three `variables` blocks using `fn::invoke` for `lookupGroup` (All group), `getPeers` (all peers), and `getPeers` filtered by `${group-devops.id}`, with results exported as stack outputs.
- Function examples added to `examples/go/main.go`: `function.LookupGroup`, `function.GetPeers` (unfiltered), and `function.GetPeers` filtered by the resolved All-group ID, with peer counts exported as stack outputs.

### Changed

- `provider.go` refactored to use `resource.All()...` and `function.All()...` spreads instead of listing every resource and function inline. Adding a new resource or function now requires editing only its registration file.
- Bumped provider, schema, and Go SDK metadata from `0.3.8` to `0.4.0`.
- `examples/go/go.mod` updated to require `github.com/mbrav/pulumi-netbird/sdk v0.4.0` with a local `replace` directive (`../../sdk`) for development builds prior to the published release.
- Regenerated Go SDK (`sdk/go/netbird/function/`) to expose all six functions with typed `Args`, `Result`, `OutputArgs`, and `ResultOutput` variants for each.

## [0.3.8] - 2026-06-06

### Changed

- Bumped `github.com/netbirdio/netbird` dependency from `v0.72.0` to `v0.72.1`.
- Bumped provider, schema, and Go SDK metadata from `0.3.7` to `0.3.8`.

## [0.3.7] - 2026-06-05

### Added

- Added `private` and `accessGroups` fields to the `ReverseProxyService` resource, tracking new fields introduced in NetBird v0.72.0's `ServiceRequest` / `Service` API types.
  - `private` (`*bool`, optional) — when `true`, the service is NetBird-only: inbound peers authenticate via WireGuard tunnel identity and an ACL policy is auto-generated from `accessGroups`. Requires `mode=http`. Mutually exclusive with SSO/bearer auth.
  - `accessGroups` (`*[]string`, optional) — NetBird group IDs whose peers may reach this private service over the tunnel. Required when `private=true`; ignored otherwise.
- Added `authorizedGroups` (`*map[string][]string`, optional) to `PolicyRule` inputs and state: a map of NetBird group IDs to lists of local users for network access authorization. Sent to the API on every `Create` and `Update`, round-tripped through `Read`, and included in the per-rule `Diff` comparison via a new `equalMapStringSlice` helper.

### Changed

- Regenerated Go SDK to expose `Private`, `AccessGroups` on `ReverseProxyServiceArgs`/`ReverseProxyServiceState` and `AuthorizedGroups` on `PolicyRuleArgs`/`PolicyRuleState`.

### Fixed

- Added `GOPATH: /home/runner/go` to the lint job and split its cache step into separate module-cache (shared key `linux-go-*`) and lint-analysis-cache (`linux-golangci-lint-*`) entries. Added explicit `go mod download` step so the module cache directory is created before the post-job cache save runs.
- Switched the build job from `actions/setup-go` built-in cache to explicit `actions/cache` steps using the same `linux-go-*` key as the lint job, enabling true module-cache sharing between the two jobs.

## [0.3.6] - 2026-06-05

### Fixed

- Fixed persistent description diffs on `Policy`, `Network`, `NetworkResource`, and `PostureCheck` when the `description` field is not declared in the Pulumi program (inputs.Description is nil). The `Diff` now skips the comparison entirely when `inputs.Description` is nil, and `Read` returns `nil` for `State.Description` in that case — so a refresh always sees nil vs nil and no spurious update is planned. Resources that do declare `description` continue to track it and detect changes normally.

## [0.3.5] - 2026-06-05

### Fixed

- Applied consistent 404 / drift handling across all resources (`Group`, `Network`, `Policy`, `NetworkResource`, `NetworkRouter`, `Route`, `DNS`, `DNSZone`): `Read` now returns an empty ID when the resource is gone so Pulumi removes it from state, and `Delete` treats 404 as success (idempotent destroy).
- Fixed false-positive description diffs in `Network`, `NetworkResource`, and `Policy` caused by a nil guard that prevented detecting when the user removed an optional description field.
- Fixed false-positive `Policy` rule diffs: rule `description` is now included in the per-rule comparison inside `Diff`.
- Fixed `Route.Diff`: `networkId` is now diffed as `UpdateReplace` (changing the parent network requires resource replacement).
- Fixed in-place slice mutation in `NetworkResource` and `DNSZone`: replaced `slices.Sort(req.Inputs.GroupIDs / DistributionGroups)` with `sortedStrings()` so the original input slice is never modified.
- Fixed `NetworkResource.Diff` group comparison: replaced sorted in-place + `slices.Equal` with `equalSlice` (order-insensitive, non-mutating).
- Fixed `NetworkResource.Read` and `NetworkRouter.Read` compound import ID parsing: replaced manual `strings.SplitN` with `parseNestedID`, which validates both parts are non-empty.

### Added

- Added `isNotFoundErr(err error) bool` helper in `util.go`: matches "not found" in the lowercased error message, since the NetBird REST client returns plain `errors.New` strings with no typed 404 sentinel.
- Added `parseNestedID(kind, id string) (string, string, error)` helper in `util.go`: splits `<parentID>/<childID>` compound import IDs and returns a clear error if either part is blank.
- Added `sortedStrings(s []string) []string` helper in `util.go`: returns a sorted clone, leaving the original slice unmodified.
- Moved shared resource-list helpers (`equalResourcesPtr`, `sortedResources`, `compareResources`) from `group.go` into `common.go` so they can be reused across resources.
- Extracted `routeCheckArgs` helper in `route.go` to satisfy `gocognit`/`cyclop` limits; added complete validation: blank `networkId`, `network`/`domains` mutual exclusion, blank entries in `domains`, `groups`, `peerGroups`, `accessControlGroups`, and `peer`/`peerGroups` at-least-one constraint.
- Updated `CLAUDE.md` with an "Established patterns" section covering: the 404 read/delete pattern, optional-field diff guards, safe slice handling, compound import IDs, parent-ID `UpdateReplace`, shared helpers in `common.go`, and Check validation completeness.

## [0.3.4] - 2026-06-05

### Added

- Added the `Route` resource (`netbird:resource:Route`) for managing NetBird network routes through routing peers or peer groups.
- Added generated Go SDK support for `Route`, including `NewRoute`, `GetRoute`, route inputs/outputs, and package construction wiring.

## [0.3.3] - 2026-06-05

### Fixed

- Normalized ordering for API-returned slice fields to reduce false positive diffs after refresh/import:
  - `DNS.domains` and `DNS.groups`
  - `Policy.postureChecks`
  - policy rule source and destination groups
  - `User.autoGroups`
- Treated nil and empty peer/resource lists as equivalent in `Group` diffs.
- Avoided tracking externally-populated `Group.resources` unless resources are explicitly declared in the Pulumi inputs.

## [0.3.2] - 2026-06-05

### Fixed

- Fixed `NetworkRouter` and `NetworkResource` imports by supporting compound import IDs in the form `<networkID>/<routerID>` and `<networkID>/<resourceID>`.
- Fixed `Peer.approvalRequired` and peer management booleans so imported peers no longer require cloud-only or client-controlled fields in Pulumi programs.
- Fixed persistent `Policy.rules` diffs caused by nil-vs-empty optional slices and API-generated rule descriptions.
- Fixed policy imports by reconstructing rule inputs from the NetBird API when stored Pulumi inputs are empty.
- Reduced false positive description diffs for `Network`, `NetworkResource`, and `Policy` when NetBird returns API-generated descriptions.

### Changed

- `Peer.Create` now returns an explicit error because peers must be imported and cannot be created through the NetBird management API.
- Documented compound import ID formats in generated `NetworkRouter` and `NetworkResource` resource descriptions.
- Bumped provider, schema, and Go SDK metadata from `0.3.1` to `0.3.2`.
- Regenerated the Go SDK so optional peer fields and updated resource descriptions are reflected for Go consumers.

## [0.3.1] - 2026-06-05

### Fixed

- Added `replace` directives in `go.mod` to redirect `github.com/dexidp/dex` and `github.com/dexidp/dex/api/v2` to NetBird's own fork (`github.com/netbirdio/dex`). Go replace directives from dependencies do not propagate to dependent modules, causing `go mod tidy` to fail with "module does not contain package `github.com/dexidp/dex/server/signer`".
- Added missing `Ipv6` field (`nil`) to `PeerRequest` struct literal in `peer.go` to satisfy the `exhaustruct` linter.

### Changed

- Bumped provider version from `0.3.0` to `0.3.1`.
- Updated CI actions: `pulumi/actions` v6 → v7, `softprops/action-gh-release` v2 → v3.
- Updated golangci-lint container image to `v2.12.2`.
- Disabled `goconst` and `gomoddirectives` linters in `.golangci.yml` to allow the dex replace override and repeated string literals.

## [0.3.0] - 2026-04-04

> **Note:** A minor version bump (0.2.x → 0.3.0) was necessary due to the large number of new resources and the scope of internal changes introduced in this release.

### Added

- **`DNSRecord`** (`netbird_dns_record`) — manage DNS records within a DNS zone. Supports A, AAAA, and CNAME record types. Fields: `zoneID`, `name`, `content`, `ttl`, `type`.
- **`DNSSettings`** (`netbird_dns_settings`) — singleton resource managing global DNS settings. Fields: `disabledManagementGroups`. Create/Update call the settings endpoint; Delete is a no-op since global settings cannot be removed.
- **`DNSZone`** (`netbird_dns_zone`) — manage DNS zones. Fields: `name`, `domain`, `enabled`, `enableSearchDomain`, `distributionGroups`. Domain changes trigger resource replacement.
- **`PostureCheck`** (`netbird_posture_check`) — manage peer posture checks used by policies. Supports all check types:
  - `geoLocationCheck` — allow/deny by country code and city, with `PostureGeoLocationAction` enum.
  - `nbVersionCheck` — minimum NetBird client version (`minVersion`).
  - `osVersionCheck` — per-platform minimum versions: `android`, `darwin`, `ios` (minVersion); `linux`, `windows` (minKernelVersion).
  - `peerNetworkRangeCheck` — allow/deny by CIDR range list, with `PosturePeerNetworkRangeAction` enum.
  - `processCheck` — required running processes per platform (`linuxPath`, `macPath`, `windowsPath`).
- **`ReverseProxyDomain`** (`netbird_reverse_proxy_domain`) — manage custom reverse proxy domains. Fields: `domain`, `targetCluster`. Read-only outputs: `type`, `validated`, `requireSubdomain`, `supportsCustomPorts`. No Update endpoint exists — all input changes trigger replacement.
- **`ReverseProxyService`** (`netbird_reverse_proxy_service`) — manage reverse proxy services. Fields: `name`, `domain`, `enabled`, `mode`, `targets[]`, `passHostHeader`, `rewriteRedirects`, `listenPort`. Read-only outputs: `proxyCluster`, `status`. New enums: `ReverseProxyServiceMode` (http/tcp/tls/udp), `ReverseProxyTargetProtocol` (http/https/tcp/udp), `ReverseProxyTargetType` (domain/host/peer/subnet). Domain changes trigger replacement.
- New `DNSRecordType` enum: `A`, `AAAA`, `CNAME`.
- New `ReverseProxyDomainType` enum: `custom`, `free`.

### Changed

- Bumped provider version from `0.2.0` to `0.3.0`.
- Refactored `equalPtr` in `util.go` from a string-only function to a generic `equalPtr[T comparable]`, replacing the separate `equalBoolPtr`, `equalIntPtr`, `equalStringPtr`, and `equalReverseProxyServiceModePtr` helpers.
- OS version check conversion logic in `PostureCheck` extracted into dedicated `toAPIOSVersionCheck` / `fromAPIOSVersionCheck` helpers to reduce nesting complexity.

## [0.2.0] - 2026-02-27

### Added

- Added comprehensive `Check` validation failures across resources, with targeted property paths and actionable error messages:
  - `Network`: non-empty `name`.
  - `Peer`: non-empty `name`.
  - `Group`: non-empty `name`, non-empty `peers[*]`, non-empty `resources[*].id`.
  - `DNS`: non-empty `name`, valid `primary`/`domains` relationship, `searchDomainsEnabled` consistency, required nameservers, nameserver `ip` and `port` validation.
  - `NetworkResource`: non-empty `name`, `networkID`, `address`, and non-empty `groupIDs[*]`.
  - `NetworkRouter`: non-empty `networkID`, non-empty `peer` when provided, non-empty `peerGroups[*]`, non-negative `metric`, and requirement that either `peer` or `peerGroups` is set.
  - `SetupKey`: non-empty `name`, valid `type` (`reusable` or `one-off`), non-negative `expiresIn` and `usageLimit`, non-empty `autoGroups[*]`.
  - `Policy`: non-empty `name`, at least one rule, non-empty rule names, source/destination presence checks, non-empty ports, valid port ranges, and non-empty IDs/types for `sourceResource` and `destinationResource`.
  - `User`: non-empty `role`, required `email` for non-service users, and non-empty `name` when provided.
- Added shared helper utilities:
  - `isBlank(string)` for consistent whitespace-aware string validation.
  - `equalResourcesPtr(*[]Resource, *[]Resource)` for stable resource list comparison in diffs.

### Changed

- Bumped provider and schema version from `0.1.4` to `0.2.0`.
- Normalized several Pulumi schema property names to camelCase for consistency:
  - `search_domains_enabled` -> `searchDomainsEnabled`
  - `network_id` -> `networkID`
  - `group_ids` -> `groupIDs`
  - `peer_groups` -> `peerGroups`
  - `posture_checks` -> `postureChecks`
  - `is_service_user` -> `isServiceUser`
  - `auto_groups` -> `autoGroups`
- Updated `User` schema contract:
  - `email`, `name`, `autoGroups`, and `blocked` are optional inputs.
  - `requiredInputs` now requires `role` (and `isServiceUser` remains required in state schema).
- Regenerated Go SDK to align with schema updates:
  - Renamed generated fields/accessors to camelCase equivalents.
  - Updated plugin/default SDK version to `0.2.0`.
  - Updated `User` generated types to pointer-capable variants where values are optional (e.g., `StringPtr`, `BoolPtr`).

### Fixed

- Corrected `DetailedDiff` semantics across resources:
  - Removed incorrect `InputDiff: true` usage where state-backed updates are expected.
  - Corrected property keys in diffs to match schema names after renames.
- Corrected immutability and replacement behavior:
  - `NetworkResource.networkID` now diffed as `UpdateReplace`.
  - `NetworkRouter.networkID` now diffed as `UpdateReplace`.
  - `SetupKey` immutable fields (`name`, `type`, `expiresIn`, `usageLimit`, `ephemeral`, `allowExtraDnsLabels`) now diff as `UpdateReplace`.
  - `User` immutable creation-only fields (`name`, `email`, `isServiceUser`) now diff as `UpdateReplace`.
- Added full `SetupKey` `Diff` implementation to avoid missing/incorrect replacement signaling.
- Fixed `User` read-path nil handling for API `IsServiceUser` to avoid nil pointer dereference.
- Fixed `User` diff comparisons:
  - Pointer-aware comparison for `name`/`email`.
  - Corrected `autoGroups` change detection logic.
  - Bool-pointer-safe comparison for `blocked`.
- Added guard in `Policy.Create` to fail fast if API response is missing policy ID.

### Breaking Changes

- Pulumi property names changed from snake_case to camelCase for several resource fields. Existing programs using old property names must be updated.
- Go SDK accessor and argument names changed to match renamed properties (for example, `Network_id()` -> `NetworkID()`, `Peer_groups` -> `PeerGroups`).
- `User` output/input type signatures changed for optional values (pointer-based inputs/outputs in generated SDK).
- Some updates that were previously treated as in-place now trigger replacement where fields are immutable by API behavior (`SetupKey`, `User` creation-only fields, router/resource `networkID`).

### Migration Notes

- Update Pulumi programs to use renamed camelCase fields listed above.
- For Go consumers, update renamed methods/fields and pointer-based optional arguments in `User`.
- Review workflows that update immutable fields:
  - Expect replacement for `SetupKey` immutable attributes.
  - Expect replacement for `User` `name`/`email`/`isServiceUser`.
  - Expect replacement when changing `networkID` on `NetworkResource` or `NetworkRouter`.
- If stack state still contains old snake_case keys, refresh/import or re-apply with updated program definitions to reconcile schema changes.
