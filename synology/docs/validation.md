# Validation scope

## 12.4-0014 — CLI 0.54.20 rebuild

The x86_64 SPK packages the official Jellyfin 12.4 image. The shared-folder
step in the generated legacy install and upgrade wizards uses `activate_v2`
across all nine locales. The generated hook gives loading, retrieval failure,
and a completed empty result distinct messages.

Package check, build, inspection against the released 12.4-0013 SPK, and
public content scans passed. Inspection found no errors or findings and reports
the existing `video-driver` resource warning. Both SPKs contain byte-identical
`conf/resource` and `conf/privilege`. The CLI reports approval retention as
unknown. Validation was artifact-only. See the [rebuild record](../wizard-share-rebuild.json)
for the artifact checksum and exact checks.

## 12.4-0013 — CLI 0.54.17 rebuild

The x86_64 package builds with CLI 0.54.17 and its templates dependency
0.44.2. It keeps Jellyfin 12.4, the official image digest, the SDK/App 0.53.25
pin, and the wrapper templates 0.41.5 pin. The generated install wizard
renders shared-folder names on DSM 7.2.1 and handles empty or failed lists.

Check, build and inspect pass. Inspection reports no findings or DSM errors
and retains the `video-driver` resource warning. The packaging and decoded
SPK pass the public content scan.

The CLI reports that upgrades require reapproval because it lists five DSM
resource registrations as removed. Direct comparison with the released
12.4-0012 SPK shows byte-identical `conf/resource` and `conf/privilege`.
Approval retention on DSM remains unverified. This rebuild has no unit test
or device acceptance results.

## 12.4-0012 — CLI 0.53.16 rebuild

Published CLI 0.53.16 (range ~0.53.16, locked 0.53.16) replaces 0.52.16; it
resolves its own templates 0.42.1. SDK/App 0.53.25, the direct templates pin
0.41.5, executor v0.53.6 and the official image digest are unchanged. Only
`synology/` changes.

Check, the x86_64 build with the previous official SPK as `--baseline`, and
inspect with the same baseline pass with no findings; DSM errors are empty and
the existing `video-driver` resource warning is unchanged from 12.4-0011.
Approval retention remains `unknown` (no executor inventory); root programs and
policy changes are empty. Compared with 12.4-0011, INFO only drops
`instuninst_restart_services`; nginx stays in `startstop_restart_services`, so
installation no longer reloads nginx while Package Center queries package
information. Scripts, resources, Compose files and payload are otherwise identical
apart from the build-numbered UI host file name. Packaging and SPK privacy scans
pass.

This is a packaging-only rebuild: unit tests and device installation were not run.

## 12.4-0011 — SDK 0.53.25 disk scratch

Published SDK/App 0.53.25 and CLI 0.52.16 (range ~0.52.16, locked 0.52.16)
replace 0.53.23/0.52.15; executor is v0.53.6 and templates remain 0.41.5.
`scripts/render.py` no longer emits a `/tmp` tmpfs; it declares
`compose.services.jellyfin.scratch: [/tmp]` and sets `TMPDIR=/tmp`. The service
already uses an explicit entrypoint and command. No memory tmpfs remains:
Jellyfin needs no in-memory sockets or lock files, and its transcode and
image caches stay in the private cache directory. Only `synology/` changes; the
official image digest is unchanged.

Runtime, hardware-acceleration, version and folder tests, the Go entry
contract, check, the x86_64 build with the previous official SPK as
`--baseline`, and inspect with the same baseline pass with no findings.
Approval retention remains `unknown` (no executor inventory). The generated
Compose has no tmpfs and binds the package scratch directory at `/tmp`.

One device pass on DSM 7.4.1 upgraded the previous official 12.4-0010
(installed for the test, `/tmp` was tmpfs mode 1777) to 12.4-0011. The package
runs and the container becomes healthy; `/tmp` is a bind of the package scratch
directory on the btrfs data volume (not tmpfs), mode 0700, owned by the package
UID/GID, writable, with `TMPDIR=/tmp`. A signed-in DSM user reaches the Jellyfin
web client through the DSM gateway. The test installation and its fixture folder
were removed afterwards. Playback, transcoding, hardware acceleration and other
DSM versions were not repeated.


## 12.4-0010 — SDK 0.53.23 folder selection

Published SDK/App 0.53.23 and CLI 0.52.15 (range ~0.52.15, locked 0.52.15)
replace the earlier candidate dependencies. Templates remain 0.41.5 and executor
v0.53.5. Only `synology/` changes; the official upstream image is unchanged.

Check, the sole declared x86_64 release build with the previous official SPK as
`--baseline`, and inspect with the same baseline pass with no findings. Historical
wizard artifacts are accepted. The baseline approval-retention field remains
`unknown` because it requires an executor inventory; no executor approval
retention is claimed. Direct archive comparison confirms identical
`conf/privilege` (`run-as: package`), service UID policy, capabilities, host
elevation, networks and media mount permissions. No root or ACL writer is added.

All five folder/wizard regression tests pass, including legacy share-only
prefill, saved two-level paths, omitted-answer postinst, nonblocking post-grant
checks, and executed DSM version fixtures for 7.1, 7.2.1, 7.2.2, 7.3.2 and
unknown versions. The Go entry contracts using SDK 0.53.23 pass where present.

Two independent real upgrades on DSM 7.3.2 start from the previous official SPK
with a legacy record containing only `shared_folders`. The silent upgrade omits
all folder answers and preserves the original record bytes. The separate native
Package Center wizard prefills the original share root, requires no new folder
choice, and submits the displayed retained selection. Its normalized record
adds an explicitly empty subpath without changing the selected folder. Both
upgrades complete at the target version with running status. Independent
readback verifies the original host source, package UID, zero effective/permitted
capabilities, unchanged synthetic file content and refused writes to the
read-only media mount. Container Manager's own NET_BIND_SERVICE bounding setting
remains present; it is not an added manifest capability.

The folder wizard heading and introduction follow the English Package Center
UI even though the account's saved language differs. Full wizard and native
chooser screenshots were retaken in English. Browsing the tree and canceling
the chooser leaves the retained root unchanged before the actual upgrade.

This focused rerun covers the previously failed baseline and legacy-upgrade
paths. The earlier two-level fresh-install checks belong to the SDK 0.53.22
candidate and remain archived with that version. Fresh installation, playback,
App sign-in, old-DSM device acceptance and broader suites were not repeated.

Scoped source/expanded-SPK privacy scans and owned fixture cleanup are recorded
with the private artifacts. Package identities are retained; the operator ran
no image deletion or prune commands. No merge, release, catalog change or
Actions enablement is part of this migration.
Earlier evidence below keeps its original version and acceptance boundaries.

## 12.4-0004 DSM path ingress migration

The gateway serves `/synopkgland/SynoPkgJellyfin/` on the DSM origin with
OIDC, dsm-users admission and App privilege unchanged. The official image,
plugin hash and native authentication exceptions are retained. Native BaseUrl,
bootstrap API, login branding and health probes share the prefix; gateway
callback declarations remain relative. Only the loopback OIDC issuer remains
in the install-port wizard. Startup health allows a 180-second warmup.
Pins are CLI 0.43.0, SDK/App 0.43.1, templates 0.38.0 and executor v0.39.0.
The build host and CLI both use Go 1.26.10, with the released Go module and
verified official Go checksums. No source override is used.

Five runtime tests, five hardware-adapter tests and three version tests pass.
The Go entry contract passes against SDK 0.43.1 and the unpacked gateway policy
with a materialized installer-selected issuer-port fixture. The retained-volume
regression proves base-path changes resynchronize native login configuration,
bootstrap API requests stay under the prefix, and unchanged subsequent starts
skip bootstrap. CLI check has no warnings; x86_64 build and inspect pass with
findings=[]. All 124 npm download URLs use registry.npmjs.org. Scoped privacy
scans cover 52 tracked wrapper files and 117 unpacked SPK files with no findings.
The SPK is unsigned. The separate Docker retention script was updated but not run.

An existing installation was upgraded in place from 12.4-0003 to 12.4-0004.
DSM reports running/status code 0 and the container is healthy. Native BaseUrl
and the generated DSM resource use the fixed package path. The old public
HTTPS port 33443 no longer listens. Data/config/cache volume mappings, read-only
media mount, existing native user IDs and a private retention marker survive;
system.xml, encoding.xml and the retained bootstrap credential hashes are
unchanged. Network and branding configuration change as intended.

The existing browser suite passes three OIDC functional tests plus two setup
tests. Both administrator and existing non-admin DSM accounts launch from the
DSM menu, complete SSO, retain distinct signed-sub identities, map the correct
native administrator policy, render the media library, read an actual video
range (206/4096 bytes), and fetch a non-empty transcoded MP4 (200/ftyp). Both
browser WebSocket handshakes return 101 under the prefix and observed script/
stylesheet responses have no failures. Native logout and reopening restore
the same identity. Anonymous native API access returns 401. The minimal A/N/X
suite passes without skips. A separate real-browser anonymous entry reaches
DSM sign-in. The App-privilege-denied browser test also passes; the fixture
user's one-App rule is temporarily denied and all original rules are restored
and compared exactly. No DSM accounts or groups are created or changed.

The final upgraded package also passes native stop/start: stop leaves no running
package container and start returns DSM running/status 0 with healthy readback.
An earlier lifecycle attempt exposed stale Container Manager project/profile
metadata on the test installation. A native same-version repair without wizard
values then failed preinst and temporarily removed package registration.
Recovery retained all named volumes/images, restored 12.4-0003 through the
supported package installation flow with explicit wizard values, and repaired
only this package's duplicate project registration. The restored original passed
stop/start before the migration and lifecycle checks were repeated. Recovery changed only package-owned fixture state.

The WebSocket probe uses upstream's current ApiKey query parameter, without
enabling legacy authorization. Media fixture selection uses its actual indexed
name and the library locator selects visible navigation. Only synthetic media
in the dedicated read-only share is used. Screenshots and private diagnostics
remain outside Git. External providers, QuickConnect, native mobile clients,
fresh installation and longer-term load are outside this acceptance scope.

## 12.4-0003 CLI 0.42.2 rebuild

This build retains the upstream Jellyfin 12.4 image digest and SSO Authentication
4.0.0.4 plugin. Published pins are CLI 0.42.2, SDK/App 0.42.0 and
executor/v0.42.0. The UI record is 0.19.2; Jellyfin uses its own UI. The wrapper
keeps templates 0.35.5 while CLI 0.42.2 resolves templates 0.37.0 internally.
The catalog still lists 12.2-0010 and the repository previously built 12.4-0002;
this refresh therefore increments only the build to 12.4-0003.

All 125 npm lockfile download URLs use registry.npmjs.org. The affected checks
passed: four Python runtime tests, five hardware-adapter tests, three Node
version tests and the Go entry-contract test against SDK 0.42.0. CLI
check passed without warnings. Build and inspect passed for the sole declared
architecture, x86_64; inspect returned findings=[]. The SPK is unsigned.
A privacy scan of tracked wrapper files and all unpacked SPK files found no
private paths, NAS aliases/addresses, thread identifiers or credentials.
Loopback runtime addresses and documentation-only fixture addresses are intentional.

One existing test installation was upgraded in place from 12.4-0002 to
12.4-0003, without uninstalling or deleting data. DSM reports running/status
code 0. The named data volume and native database remain present; system,
encoding and branding XML hashes, the retained bootstrap credential hash and
OIDC fingerprint are unchanged. Container readback retains the package UID,
non-privileged runtime, cap_drop ALL and read-only media mount. An administrator
opened Jellyfin through DSM launchApp and the generated menu CGI; both reached
the native login page on HTTPS port 33443. This is a bounded open check, not a
repeat of the broader identity, playback or lifecycle suite.

Ingress limitation: this OIDC Compose manifest passes CLI 0.42.2 check but the
CLI still generates /webman/3rdparty/SynoPkgJellyfin/sso/open.cgi and a native
HTTPS listener on port 33443. It does not generate
/synopkgland/SynoPkgJellyfin/; that requested path returns HTTP 404 on the test
installation. The fixed /synopkgland/<package>/ contract in this CLI applies
to daemon.ingress. No manual proxy or upstream source change was added to
emulate that separate contract. Acceptance of that exact path remains pending
SDK/CLI support or an approved architecture change.

## 12.4-0002 CLI 0.41.9 acceptance

The final repackage pins SDK/App 0.38.2, CLI 0.41.9, templates 0.35.5 and
executor/v0.38.2. All 123 npm lockfile download URLs use registry.npmjs.org.
The official registry's .com endpoint supplied bytes after direct .org requests
returned HTTP 403; a subsequent offline install used the required .org registry.
No mirror URL, development override or toolchain source patch is in the package.

The x86_64 build and inspect pass with `findings=[]`. The final SPK is
29,548,544 bytes with SHA-256
`dcad2b5c9b4618e5bccef1f97f5b828eb7490641af08a74f98a4b234c0e3968c`.
This is byte-identical to the previously inspected artifact. Wrapper diff and
expanded-SPK privacy scans found no private information. The final artifact
was installed again through the supported CLI flow with no wizard overrides;
the existing dedicated Jellyfin share and port choices were retained. DSM
reports 12.4-0002 running with status code 0. Earlier readback confirmed the
package UID, nonprivileged container and read-only dedicated `/media` mount;
those unchanged properties were not separately retested.

`npm run e2e:smoke` passes **A / N / X: 3 executed, 3 passed, 0 skipped** on
the assigned device using its direct DSM HTTPS origin. CLI 0.41.9 accepts the
self-signed DSM and gateway certificates; no tunnel or App/test/helper patch
was used. The first direct run passed A/X but N correctly reached
`app_privilege_denied`: the existing non-admin test account lacked this App's
permission. Only the `SYNO.SDS.SynoPkgJellyfin.Instance` user rule was granted
through DSM's supported App Privileges API, with successful readback. Group
membership was unchanged, and the smoke verifies N is not an administrator.
Repeating the smoke after this fixture correction passed all three roles.
The `app-privilege` entry policy was preserved.

Only build, inspect, install and minimal smoke were repeated for this final
CLI change. The full e2e and regression suites were not rerun. The smoke's
`#loginPage` marker proves that Jellyfin's native login UI loads after DSM
admission; it does not certify native OIDC JIT identity, media playback or
full lifecycle behavior. Prior results below retain their original scope.
No release tag, publication, catalog entry or Actions change is included.

## 12.4-0002 CLI 0.41.8 rebuild (historical)

SDK/App 0.38.2, templates 0.35.5 and executor/v0.38.2 remain pinned; CLI is
now 0.41.8. Every npm lockfile URL points to registry.npmjs.org. Direct requests
to that endpoint returned HTTP 403 on the build host, so its official
registry.npmjs.com endpoint supplied the download, followed by a successful
offline npm install using the required registry.npmjs.org setting.
No App or toolchain source override is used.

The x86_64 build and inspect both pass with `findings=[]`. The SPK contains
29,548,544 bytes and has SHA-256
`dcad2b5c9b4618e5bccef1f97f5b828eb7490641af08a74f98a4b234c0e3968c`.
The wrapper diff and expanded SPK privacy scan checked 117 items without
private-address, machine-name, local-build-path or task-ID findings. The
CLI 0.41.6 image-locking port loss no longer blocks the build.

The assigned device was upgraded in place from 12.2-0010. The first client
request timed out while DSM continued acquiring the new image. Native
installation subsequently completed, but startup refused the retained legacy
media share because the package account lacked read access. Reapplying the
same SPK through the supported installer choices `CHANGE_media=true` and
`media=Jellyfin` selected the manifest's dedicated share. Existing App data and
port selections were retained. DSM reports 12.4-0002 running; container readback
confirms a nonzero package UID, no privileged mode, `cap_drop: ALL`, and the
dedicated Jellyfin share mounted read-only at `/media`. Default gateway HTTPS
33443 and issuer 29490 were retained. No DSM settings or unrelated Apps changed.

Only the requested build, inspect, install and A/N/X acceptance work was run
for this CLI bump; the full e2e and regression suites were not rerun. The
existing secrets-file normal account was independently confirmed absent from
the administrators group. The smoke executed A, N and X with no skips. DSM
was reached through an HTTP SSH tunnel to port 5000. The gateway's separate
HTTPS port also needed forwarding after the first connection-refused run.
The subsequent A/N attempts reached the gateway but failed with
`ERR_CERT_AUTHORITY_INVALID`; X reported `ERR_CONNECTION_REFUSED` during its
anonymous entry flow. These failures do not establish successful admission
or denial. No test or helper was modified, and the App entry remains
`app-privilege`. Raw traces and device details remain outside Git.

Certificate acceptance was subsequently fixed in CLI 0.41.9. This earlier
attempt paused without changing the App or helper. Its SSH tunnel was closed;
no release or catalog change was made. The later CLI 0.41.9 run uses the
direct DSM HTTPS origin.

## 12.4-0002 earlier CLI 0.41.6 attempt (historical)

The repackage retains the official Jellyfin 12.4 image index digest and original
SSO plugin. SDK/App 0.38.2, CLI 0.41.6, templates 0.35.5 and executor/v0.38.2
are pinned without development overrides. There is no wrapper UI dependency.
The wizard declares the dedicated Jellyfin share (read-only media) and native
port selection. The upstream OIDC provider receives the selected loopback issuer
port using the documented SDK runtime binding; configuration fingerprints include
that port so retained App data is resynchronized when it changes.

`npm ci --ignore-scripts --offline --registry=https://registry.npmjs.org` passes
from integrity-checked official npm bytes; direct registry.npmjs.org requests
returned HTTP 403 on the build host, so the same official registry's
registry.npmjs.com endpoint supplied the initial downloads. The lock retains
canonical registry.npmjs.org URLs and official integrities. Four runtime tests,
five hardware-adapter tests, three version tests and the Go App-entry contract
package pass. CLI check passes with no warnings. Rendering is reproducible.
The Docker retention integration test is updated for the selected issuer port
but has not run for this rebuild.

CLI 0.41.6 blocks the SPK build with
`COMPOSE_STORAGE_INIT_INVALID: runtime port must reference install.ports`.
Its `dist/standalone/compose.js` `lockComposeImages` function passes
`installSettings` but omits `installPorts` when calling `readComposeApp`.
The earlier manifest-validation path passes both. SDK 0.38.2 correctly rejects
the missing port definition in `compose/plan.go`. The failure reproduces
offline by loading this valid manifest and calling
`lockComposeImages(manifest, 'x86_64', false)`; it is independent of registry
connectivity. This CLI defect is fixed by the subsequently released 0.41.8.
No SDK/CLI patch or App-side workaround was included.

The initial image lookup also returned HTTP 403 from Docker Hub. The CLI's
documented metadata mirror transport advanced the build to the port-binding
failure without changing the upstream repository or pinned image digest.
No SPK was produced, so inspection and the SPK privacy scan are blocked.

The new minimal CLI-helper smoke suite retains the existing e2e suite and uses
Jellyfin's native `#loginPage` marker after DSM admission. A, N and X were all
executed against the designated test device with an existing non-admin account
from the project secrets file; none were skipped. All three failed before App
entry with browser `net::ERR_CERT_AUTHORITY_INVALID`. This was a direct-HTTPS
test transport failure and does not establish App authentication behavior.
For the next run, use an SSH tunnel from the build host: forward a free
loopback port to the device's DSM HTTP port 5000, set
`DSM_E2E_URL=http://127.0.0.1:<port>/`, then close the tunnel after the run.
Keep the tests and helper unchanged; no certificate bypass is needed.
The existing installed package remains 12.2-0010 with DSM status `start_failed`; the blocked rebuild was not installed.
No accounts or device settings were changed. Device identity and raw traces
remain outside Git. A/N/X must be rerun on the rebuilt artifact after the CLI
port-binding fix is available, using the SSH tunnel transport above.

These observations describe the earlier attempt only; the later CLI 0.41.8
validation is recorded separately. No release, catalog or CI change is included.

## 12.2-0006 port change

Four runtime tests, five hardware-adapter tests, three version tests and
published CLI 0.26.0 check/build/inspect pass locally. The built SPK declares
HTTPS 33443 consistently in `conf/resource`, `sso/gateway.json` and
`sso/native-nginx.conf`; its nginx listener no longer uses 29443. The regression
test fails against the previous 29443 declaration. The loopback issuer (29490),
streaming backend (29496) and bootstrap server (29497) are unchanged.
No NAS installation, upgrade or coexistence test has been run for this build.
Earlier device results below apply to their named builds only.

## 12.2-0006 SDK/CLI 0.28.0 pin

Pins moved to published CLI/templates/SDK/App `0.28.0` with `executor/v0.27.0`
(Go 1.26.10, UI 0.14.4 unchanged). `npm ci --ignore-scripts` installed the
locked packages; no source overrides were set. Ran locally on macOS:
`npm test` (runtime, hardware-adapter and version tests pass),
`synopkgland check --json` (ok), `synopkgland build --arch x86_64 --json`
(produced `SynoPkgJellyfin-12.2-0006-x86_64.spk`) and `synopkgland inspect`
(ok, no findings). `tests/retention_test.py` needs a storage-init binary and
Docker and was not run. The SPK is unsigned. No NAS installation, upgrade or
slow-start test has been run for this build, so slow-NAS behavior is
unverified on a device.

## Release inputs

Jellyfin `12.2-0002` uses published CLI/templates/SDK/App `0.21.0`,
`executor/v0.20.0`, and UI `0.12.5`. The npm lock matches public registry
integrities. SDK/App `0.21.0` is selected because published CLI `0.21.0` maps
that SDK version to the existing executor release. SDK/App `0.21.1` is newer,
but this CLI instead requests the nonexistent `executor/v0.21.1` for it.
Release builds use published modules without local source substitutions.

Affected Python and Node tests, Linux check/build/inspect pass. Inspect reports
`findings=[]`, `host-uid-listener-health`, and `/System/Ping` HTTP 200. GPU
inspection reports native `video-driver`, GID source `videodriver`, runtime
Intel render-node discovery, and software fallback. The official Jellyfin
12.2 image and original SSO Authentication 4.0.0.4 plugin remain hash pinned.
Plugin `targetAbi` 10.11.0.0 is a minimum ABI, not exact version equality.

## Release device verification

Upgrading the published `12.2-0001` SPK to the release artifact on Intel
Celeron J4025 / DSM 7.4 retained the native system configuration byte for byte,
a package-private data marker, and the selected read-only media share. DSM
main-menu entry and one-click sign-in created a signed-sub native administrator
session with the expected role. Native
GPU discovery supplied renderD128 and videodriver GID; the adapter selected VAAPI
automatically. Native stop/start both returned success; stop left no running
package container, and restart retained VAAPI, the render mapping and GID with
healthy HTTP readback. Real 30-second H.264 1080p to 720p playback used `h264_vaapi`,
returned HTTP 200 and 6,192,959 bytes, and decoded completely without errors.

A fresh installation of the same release artifact on a no-GPU DSM 7.3.2 machine
uses the package UID with no GPU devices or supplementary groups, encoding
`none`, and read-only media. A synthetic 30-second H.264 1080p source played
through Jellyfin's real HTTP transcode route at 720p using `libx264`:
HTTP 200, 5,544,017 bytes, and a complete error-free client decode. Native
uninstall and independent readback confirmed the package, container, project,
owned volumes and disposable share absent; the retained DSM identity and
official Container Manager remained.

The official image was cached. The native registry preflight can emit
`COMPOSE_IMAGE_DENIED` even when installation/start succeeds with that image;
these observations do not establish an uncached image pull. Test-browser
certificate tolerance is separate from certificate-validity acceptance.

## Earlier bounded acceptance

The reviewed Intel implementation was previously tested on Celeron J4025,
DSM 7.4 and Container Manager 24.0.2. Fresh initialization selected VAAPI after
the upstream FFmpeg probe. Readback showed the package UID, native videodriver
GID, only renderD128 mapped with rw access, read-only media, cap_drop ALL,
no-new-privileges, and no privileged container. DSM adds NET_BIND_SERVICE to
the bounding set; effective, permitted and ambient capabilities were zero.

The same 30-second H.264 1080p source was transcoded to 720p. Automatic VAAPI
used `h264_vaapi`, software used `libx264`, and the manually selected native
QSV option used `h264_qsv`. All returned HTTP 200 and fully decoded outputs.
Native stop/start preserved GPU mapping and another VAAPI playback passed.
The separate no-GPU path used software. These earlier results cover that
implementation; the release verification above records the published pins.

One earlier clip comparison measured 4.00 container CPU seconds with VAAPI
and 29.40 with software. It was a single bounded sample including App work,
not a sustained-load or image-quality benchmark. Automatic QSV, HEVC/AV1
encoding, HDR tone mapping, non-Intel GPUs, hotplug and long-running load are
outside the verified scope.

Earlier browser acceptance covered DSM main-menu entry, one-click DSM sign-in,
distinct administrator and ordinary signed-sub JIT identities, role mapping,
read-only media streaming, native logout/reopen, anonymous 401 refusal and
App-privilege-denied 403. Those broader identity tests are not repeated by a
narrow release refresh. DSM App privilege and media-share permission are
separate requirements; selecting a folder does not grant access.

## Limits and retention

Web sign-in uses the plugin's native **Sign in with DSM** button. Automatic
browser bridging interferes with its hidden initialization iframe and is
omitted. TV/mobile native clients cannot use this DSM-only ingress. Native
session expiry and DSM account revocation remain separate boundaries. DLNA
is disabled and needs a separate discovery/multicast design.

Runtime may use any core with a low CPU weight (`cpu_shares: 256`) so DSM and
other services win under contention, and has a 2 GiB memory ceiling. On a
12-core Linux host with the pinned image, idle anonymous memory was 119 MiB and
concurrent software 1080p-to-720p transcodes peaked at 423, 729 and 1034 MiB
for one, two and three streams; three streams exceed the former 1 GiB ceiling. Named App data volumes
remain after uninstall, including delete-data requests. Fixture cleanup removes
only the verified owned volumes/share and retains DSM's package identity and
the official container engine. There is no installed root purge hook.

A two-boot Linux retention test previously verified reconfiguration of the SSO
provider after SDK client-secret regeneration. The package retains the native
bootstrap credential in its private volume with mode 0600 and uses supported
Jellyfin APIs to synchronize the provider. User filesystem access continues to
use the fixed package account rather than the signed-in user's ACL.

## 12.4-0005 dependency release

CLI 0.47.1 and SDK/App 0.46.1; local unit tests, release build, inspect
with no findings, official npm registry verification and scoped source/SPK scans passed.
Package Center WebAPI upgrade from 12.4-0004 passed without 4541;
package readback confirmed the new version running.
See `shared-folder-release.json` for exact SPK hashes and bounded evidence.
Uninstall retains shared-folder data and the package-account ACL by DSM design.


## 12.4-0009 request-scheme callback repair

The wrapper removes the SSO plugin's HTTPS scheme override. The unchanged
plugin builds callbacks from the request scheme and host after Jellyfin's
forwarded-header middleware. The existing network declaration trusts only the
loopback gateway. SDK 0.50.7 reconstructs forwarded scheme/host/port from the
current request and replaces caller-supplied forwarding headers. No broader
proxy trust or HTTPS redirect is added. HTTP retains the SDK's unencrypted
connection warning.

The retained-volume fingerprint now includes the rendered provider declaration.
This forces the supported provider-update API to remove the old override on
upgrade even when credentials, issuer port and base path are unchanged. The
regression first reproduced both the forced scheme and skipped update, then
passed after the fix. It also checks the posted provider, loopback proxy trust
and unchanged-configuration bootstrap skip. The gateway contract checks HTTP,
HTTPS and HTTP again with forged forwarding headers.

Local checks passed with locked CLI 0.48.13 and SDK 0.50.7: six runtime tests,
five hardware-adapter tests, three version tests, the Go entry contract, manifest
check, x86_64 release build and SPK inspect (`findings=[]`). The upstream release
remains 12.4; the package build increases from 0008 to 0009. The image and plugin
pins are unchanged. Package scripts run as the package account; the container
uses the package UID/GID with all capabilities dropped and no added capability.

An in-place Package Center WebAPI upgrade from 12.4-0008 to 12.4-0009 completed
with running readback. After a package stop/start, fresh browser contexts tested
HTTP, HTTPS and HTTP in that order. Each captured the actual authorization
redirect URI and callback, verified they stayed on the requested origin, reached
the native home and read the signed-in native administrator through `Users/Me`
with status 200. Both HTTP contexts displayed the unencrypted warning. The
running Jellyfin process had a nonzero UID, read through an unprivileged login.
Device access used the registered administrator and scoped Package Center APIs;
no root shell, system-setting change or account change was used.

Screenshots, sanitized callback evidence, artifact digest and gate outputs are
provided in the delivery library. This bounded callback check does not repeat
non-administrator/denial, media playback, hardware-transcode, uninstall, reboot
or mobile-client acceptance. Approval retention remains unknown without a
matching baseline SPK and executor inventory. Merge, annotated tag and release
publication remain separate delivery steps.

An additional stop/start performed while improving screenshot capture failed
before the package's start script: prestart returned zero, then DSM reported
`start_failed` / status 272 and the start WebAPI returned 4580. A read-only
Container Manager query showed the package project stopped; no backend/issuer
listener remained. The cause is unresolved within unprivileged diagnostics.
A same-version Package Center reinstall with retained data restored `running`,
and the callback sequence was repeated afterward. This is a separate lifecycle
observation, not a certified repeated-restart pass or an identified callback
regression. No system settings, other package or privileged repair was changed.
