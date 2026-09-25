# ROG media pipeline map

This map describes the checked-out HyperFrames revision (`f0e637375`) for a Linux/AMD ROG worker. It is an operational inventory, not a deployment or compatibility guarantee.

## Component path

```text
HTML composition + assets
  -> @hyperframes/cli (validate/preview/browser capture)
  -> @hyperframes/core (parse, deterministic runtime, timeline/frame adapters)
  -> @hyperframes/engine (seekable browser frame capture)
  -> @hyperframes/producer (frame plan, encode, mux, audio mix, manifest)
  -> MP4/WebM plus render artifacts
  -> operator/n8n/media consumer outside this repository
```

- **Studio** is the authoring UI and studio server. It is not required for headless production rendering.
- **CLI** is the operator entry point (`@hyperframes/cli`, binary `hyperframes`) and owns composition creation, lint/check, preview, render, capture, audio/transcription helpers, and browser/FFmpeg detection.
- **Core** owns composition parsing/runtime and frame adapter contracts. Rendering must remain deterministic.
- **Engine** captures seekable browser frames for the producer.
- **Producer** exports the programmatic render pipeline and server/distributed entry points. It encodes/muxes output and writes a render manifest.
- **Player** plays HyperFrames compositions/video in a web component; it is a downstream presentation surface.
- **SDK/CLI packages** are distribution surfaces. A worker should pin the monorepo revision and build artifacts rather than tracking an unpinned global CLI.

No n8n node, webhook, credential, or production destination is defined in this repository. n8n is a downstream orchestrator: it may submit approved render jobs and collect explicit output/manifest paths, but transport, queueing, auth, retries, and retention belong to the worker/n8n integration layer.

## Commands

Repository development commands use Bun, not pnpm:

```bash
bun install
bun run build
bun run test
bun run lint
bun run format:check
```

Narrow checks:

```bash
bun run --cwd packages/cli test
bun run --cwd packages/producer test:unit
bun run --cwd packages/engine test
bun run --cwd packages/studio test
bun run validate:release-channel
bun run verify:packed-manifests
```


## Ports and process ownership

- The normal production path is a bounded CLI/SDK render process and does not require a listening port.
- Studio/preview/check commands may start local HTTP servers; use their command-specific host/port options and bind to loopback unless remote access is explicitly required.
- Producer `server`/`distributed` entry points introduce a network service boundary. They require explicit bind address, port, authentication, job limits, and process supervision before exposure.
- Do not publish Studio, preview, or producer ports on the LAN merely for convenience.

This audit did not start a listener or change firewall/network state.

## Storage and artifacts

Treat these as distinct operator-managed locations:

1. Source composition/assets (revision-controlled).
2. HyperFrames/Bun/Puppeteer caches (rebuildable; not output evidence).
3. Per-job scratch/frame/audio intermediates (large, disposable after verification).
4. Final video/audio/manifest (retain according to media policy).
5. Worker logs and status metadata (do not put secrets in logs).

Use a per-job directory to prevent collisions. Write final artifacts atomically where possible, include job/composition identity in the manifest, and verify the manifest path before telling n8n an asset is complete. Exact CLI output-path flags vary by command; inspect `hyperframes <command> --help` for the pinned build rather than guessing.

## FFmpeg and GPU reality on this ROG

The current CLI encoder detection recognizes software `libx264` and Apple `h264_videotoolbox`. `gpuRequested` does not itself prove Linux VAAPI availability. This ROG has AMD graphics but no NVIDIA stack; `nvidia-smi`/NVENC assumptions are invalid.

For the checked-out revision:

- require FFmpeg/FFprobe discovery to pass before a job;
- verify `ffmpeg -encoders` includes `libx264` for the reliable Linux fallback;
- use CPU H.264 unless a tested VAAPI configuration is explicitly added and verified;
- do not treat launch success as proof of hardware encoding;
- measure wall time, CPU, memory, and output correctness for representative long/HD jobs before setting concurrency.

Audio/video sync and final codec/container compatibility are output gates, not inferred from process exit.

## n8n/media handoff

Recommended boundary:

```text
n8n (authenticated submission)
  -> controlled worker API/queue (outside this repository)
  -> isolated render workspace
  -> CLI/SDK render
  -> ffprobe + manifest/schema checks
  -> immutable final artifact location
  -> n8n completion event containing IDs/paths, not secrets
```

The worker should expose explicit job states (`queued`, `running`, `validating`, `succeeded`, `failed`), idempotency keys, concurrency limits, timeouts, and artifact retention. n8n must not invoke arbitrary repository paths or pass unvalidated HTML into a privileged worker.

## Failure and recovery

| Failure | Containment |
| --- | --- |
| Browser/composition runtime error | Reject before frame production; preserve diagnostic logs |
| FFmpeg/FFprobe missing or encoder absent | Fail preflight; do not produce a partial final file |
| Worker killed mid-render | Quarantine per-job scratch; final artifact is absent/incomplete and not published |
| Invalid duration/sync/manifest | Mark failed; retain diagnostics and job metadata |
| n8n timeout/disconnect | Worker continues idempotently; consumer retries status lookup, not duplicate job creation |
| Revision incompatibility | Pin prior known-good revision and render package; run canary before upgrade |

Never overwrite a known-good final artifact during a retry. Use a new job/version identifier and atomic promotion only after validation.

## Safe worker sequence

1. Pin the HyperFrames revision and built CLI/SDK artifacts.
2. Run `bun run validate:release-channel`, package/schema checks, and relevant tests.
3. Preflight Bun/Node, browser, FFmpeg/FFprobe, encoder, disk, and output path.
4. Allocate an isolated per-job scratch/output directory.
5. Run `lint` and `check` for HTML compositions.
6. Render one representative non-production project.
7. Verify existence, nonzero size, ffprobe stream metadata, expected duration, A/V sync, and manifest identity.
8. Promote atomically and make the result available to the controlled n8n consumer.
9. Retain logs/metrics; clean scratch only after successful verification and policy retention.

Composition gates:

```bash
npx hyperframes lint
npx hyperframes check
```

A release worker should use the CLI built/pinned from the candidate revision, not an unrelated `npx` resolution.

## Runtime and host dependencies

- Bun for workspace commands/build/test.
- Node.js for release/schema/package verification scripts and built CLI entry points.
- A Chromium-compatible browser managed through Puppeteer (`puppeteer-core` plus `@puppeteer/browsers`) for composition checks, capture, and rendering.
- FFmpeg and FFprobe for encode/mux/probe and audio preparation/transcription paths.
- Sufficient local storage for browser binaries, generated media, scratch/frame data, logs, and final artifacts.
- Fonts/assets referenced by the composition; render-time network fetches are prohibited by project conventions.

Studio is optional. Producer/server/distributed entry points are library/server surfaces and should be wrapped explicitly if the ROG worker exposes them.
