# shortvideogenerator

**Design plan only.** This repository describes a proposed tool. There is no runnable application, trained model, or installer here yet.

Turn one long video into a small set of shorts that a viewer can understand without seeing the source. Each short uses one continuous interval of the original recording. Keep the speaker's words, order, timing, and qualifications intact. Never splice separate remarks together to manufacture a conclusion.

[Selection algorithm](#how-to-find-a-complete-thought) · [Library choices](#recommended-libraries) · [Performance](#performance-and-memory) · [Installers](#windows-and-linux-installers) · [Evaluation](#how-to-measure-success) · [Roadmap](#delivery-plan)

## What a good cut looks like

Consider this illustrative excerpt from a workshop recording.

| Source time | What the viewer hears | Editing decision |
| --- | --- | --- |
| 12:00–12:05 | “That's the second one. We'll come back to it.” | Skip the reference to an earlier slide. |
| 12:05–12:11 | “Why does a phone recording sound echoey in a small room?” | Start here. The question establishes the subject. |
| 12:11–12:24 | “Hard walls reflect your voice back to the microphone. Moving the phone closer makes your direct voice louder relative to those reflections.” | Keep the explanation with the question. |
| 12:24–12:31 | “But if you get too close, breath noise takes over. Try a handspan away and slightly off to one side.” | Keep the caveat and the practical answer. |
| 12:31–12:37 | “Now let's open the editing software.” | Stop before the next task. |

Select **12:05–12:31** before adding any available silence. A cut at 12:24 could sound finished while losing advice that changes what the viewer should do. If the maximum length is 20 seconds and no shorter complete version exists, skip this passage.

## Product scope and defaults

Start with a local command-line tool for interviews, lectures, narrated demonstrations, and podcasts with video. Prioritize intelligible speech. A complete answer, a problem with its solution, or a story with a resolution can each make a good short.

| Setting | Proposed first release |
| --- | --- |
| Input | One local MP4, MOV, MKV, or WebM with a decodable video stream. Allow explicit audio and subtitle track selection or a timed SRT/VTT sidecar. |
| Output | Up to five distinct, non-overlapping MP4s, 20–60 seconds each, targeting 40 seconds. Make count and durations configurable. |
| Presentation | Vertical 1080 × 1920 with fit and padding by default. Offer source aspect ratio, reviewed crop, sidecar captions, or burned-in captions. |
| Language | Validate English first. Detect and report other languages. Require a matching language pack or return review-only candidates. |
| Compute | CPU by default, optional acceleration after a capability check. Work offline once model files are available. |
| User control | Support an analysis-only run, editable boundaries, locked selections, excluded time ranges, and rendering from a saved plan. |

A successful run writes a versioned `plan.json`, a concise selection report, and one numbered video and optional subtitle file per accepted clip. Keep transcripts and caches local. Never upload media or publish clips automatically. If evidence is insufficient, produce a useful report with zero automatic exports. For silent or purely visual footage, offer review markers from shot changes when enabled. Visual storytelling needs separate evaluation.

## Recommended libraries

These are the initial engineering choices. Pin compatible versions after benchmarking the complete pipeline on both operating systems. Links lead to the relevant upstream documentation.

| Role | Preferred tool | Why it belongs in the design |
| --- | --- | --- |
| Probe, cut, scale, caption, mux | [FFmpeg](https://ffmpeg.org/ffmpeg.html), [ffprobe](https://ffmpeg.org/ffprobe.html), [filter documentation](https://ffmpeg.org/ffmpeg-filters.html) | Keep pixel and audio processing in native code. Run a small number of subprocesses with explicit stream mapping. |
| Timestamp-aware audio decode | [PyAV](https://pyav.org/docs/stable/api/time.html) | Read decoded frames and their time bases in process. Reuse the dependency already used by faster-whisper. |
| Speech recognition and voice activity detection | [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [CTranslate2](https://opennmt.net/CTranslate2/quantization.html), integrated Silero VAD | Word timestamps, speech filtering, and quantized CPU inference. Start with Whisper small in INT8 where supported. Compare smaller models on actual clip quality. |
| Semantic similarity | [Sentence Transformers](https://www.sbert.net/docs/sentence_transformer/usage/efficiency.html) for export, [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) for English, [ONNX Runtime](https://onnxruntime.ai/docs/performance/tune-performance/threading.html) for inference | Batch short utterances into 384-dimensional vectors. Ship a tokenizer and exported model. Keep the training framework out of the installer. |
| Numerical work | [NumPy](https://numpy.org/doc/stable/reference/generated/numpy.cumsum.html) | Use contiguous arrays, cumulative sums, and batched dot products for repeated scoring work. |
| Optional visual evidence | [PySceneDetect](https://www.scenedetect.com/docs/latest/api/detectors.html) with OpenCV | Evaluate adaptive shot detection only where it improves cuts. Avoid a full video scan in the default speech workflow. |

Use Python for coordination, with standard-library argument parsing, typed records, subprocess management, logging, and JSON. Keep the selection engine independent of codecs and inference libraries so it can be tested on a small timed transcript. Start with one process, local files, and bounded worker queues. Add a database, service, or additional model only for a measured need.

## From media to a reliable timeline

1. **Probe once.** Record container and stream start times, time bases, duration, rotation, pixel aspect ratio, color metadata, channel layout, language tags, and available decoders. Ignore attached cover art. Preview the selected tracks and reject ambiguous or invalid inputs with actionable diagnostics.
2. **Use one clock.** Define zero at a shared source presentation origin. Keep each stream's original presentation timestamps (PTS) and rational time base. Store normalized intervals as integer microseconds with an inclusive start and exclusive end. Preserve delayed audio and negative starts. Never derive time from frame number divided by nominal frame rate.
3. **Reuse reliable captions.** Validate cue order, coverage, text density, language, and agreement with sampled speech. Prefer a user-supplied trusted transcript. Mark cue-level timing as coarse and refine uncertain boundaries with local recognition. Fall back to transcription if captions are unusable.
4. **Transcribe in bounded windows.** Decode the chosen audio once into a rolling mono 16 kHz buffer. Start with 60-second windows and 2 seconds of overlap. Map samples back to source PTS, retain pauses, and split at discontinuities. Consume recognizer output incrementally. Merge overlapping words by time and text, favoring the window interior. Flag disagreements for review.
5. **Build utterances.** Group words using punctuation, pauses, question/answer cues, and available speaker labels. Treat speaker changes as evidence, never automatic cut points. Preserve word IDs, confidence, cue provenance, and uncertain timing. Avoid depending on speaker identification for basic operation.

The analysis artifacts are a media description, timed words and utterances, candidate intervals with reasoning, and a final edit plan. Each stage consumes a documented schema. Retain the source fingerprint, selected streams, model revisions, scoring version, configuration, and original and adjusted boundaries so a reviewer can reproduce a decision.

## How to find a complete thought

### 1. Find plausible starts and endings

Embed each utterance once. Split long utterances at clauses before tokenization limits are reached. Apply the model's attention-mask-aware mean pooling and normalization, then compare exported embeddings against the reference implementation.

Compare short windows on both sides of each gap. Combine changes in topic with pauses, sentence endings, and explicit transitions. Propose starts at questions, named subjects, problems, or new claims. Propose ends at answers, results, examples that resolve the claim, or story conclusions. A camera cut alone says little about whether an idea is complete.

### 2. Enumerate and repair candidate intervals

For each start, use two advancing indices over sorted end times to find lengths within the configured range. Also consider shorter complete passages for expansion by adjacent relevant sentences. Never pad with unrelated material to meet a minimum. If the entire source is shorter than the minimum, report that constraint immediately.

Inspect the previous and next two utterances as context. Apply the following rules before ranking.

| Problem | Repair or disposition |
| --- | --- |
| “That is why it failed” with no subject | Expand backward to the nearest sentence that identifies the subject. |
| Answer depends on an unheard question | Include the question. Allow a standalone answer if it restates the problem. |
| Unfinished list, open question, or missing result | Extend through the resolution. Reject if it would cross the maximum length or an excluded range. |
| Following sentence corrects, negates, or limits the claim | Include the qualification. Flag uncertain meaning for review. |
| “As you can see here” depends on a slide | Check that the demonstration is present and legible in the chosen layout. Otherwise require review. |
| Low confidence at an edge, repeated ASR text, or unreliable timing | Retry a small local window or route to review. Never invent missing words. |

Limit repairs to nearby boundaries, recheck both edges after expansion, and deduplicate identical intervals. Reject cuts through speech, disallowed ranges, or broken timestamps. Use punctuation, lexical patterns, and local semantic similarity as evidence. These heuristics cannot prove that a passage is faithful, so keep an explicit review state alongside accept and reject.

### 3. Score, refine, and choose a set

Start with an interpretable score. Normalize each feature to the range 0–1 and keep the individual contributions in the report. The initial weights and cutoffs below are tuning hypotheses.

| Weight | Feature | Evidence |
| ---: | --- | --- |
| 30% | Independent opening | Specific subject or clear question, few unresolved references |
| 25% | Resolution | Answer or consequence present, no dangling promise or correction |
| 20% | Focus | Utterances related to the same central idea, limited topic drift |
| 15% | Clean boundaries | Complete words and sentences, nearby pauses, reliable timing |
| 10% | Presentation | Intelligible speech, little dead air, reasonable proximity to target duration |

Require the opening and resolution to each score at least 0.7 and the total to reach 0.75 for automatic selection. Hard failures always override scores. Keep the highest-scoring candidates in each five-minute block, then fill a bounded shortlist from the remaining global leaders. This gives quieter sections a chance to contribute.

Refine proposed edges in nearby speech-free gaps, initially allowing up to 150 ms of lead-in and 250 ms of tail. Snap to actual presentation frames without losing words. Recheck duration, exclusions, and overlap on the adjusted intervals. If no safe edge exists, mark the clip for review.

Reserve valid user-locked clips first. Repeatedly choose the best remaining score after subtracting a penalty for similarity to already selected clips. Discard temporal overlaps and near-duplicates identified by both transcript overlap and embedding similarity. Stop when the requested count or quality floor is reached. Break ties by earlier source time. This greedy approach is easy to audit and can miss a better combination. Compare it with count-limited weighted interval scheduling if overlap causes frequent omissions.

### 4. Make review inexpensive

For every proposed short show its source times, first and last lines, adjacent context, score breakdown, and any warnings. A reviewer can change boundaries or lock a clip in the saved plan. Validate edits against the source fingerprint and timeline before rendering. Report conflicting locks instead of silently shifting either clip. Keep manual decisions separate from model scores. Changing caption style should only invalidate rendered outputs.

## Rendering and verification

- Seek to a preceding seek point and decode through the selected boundaries. Use FFmpeg's accurate transcoding path with timestamp-aware video and audio trimming. Rebase both streams against the same clip origin, preserving relative offsets. Reserve stream copy for verified compatible keyframe cuts.
- Render from the original once per selected clip. Apply rotation, aspect correction, layout, captions, and encoding in one filter graph. Preserve slides and multiple speakers with padding. Make subject tracking optional and fall back to fit when tracking fails. Handle HDR with a tested conversion preset or require review.
- Start with H.264 video, 8-bit 4:2:0, AAC audio when present, and MP4 fast start. Preserve source timing unless a constant frame rate is requested. Keep original program audio separate from the mono analysis stream. Check encoder and subtitle filter availability before starting costly work.
- Shift subtitles to clip time, clamp cues to the final interval, and wrap on phrase boundaries. Check contrast, font coverage, reading speed, and safe margins. Escape subtitle content and filter arguments independently.
- Write to a temporary file on the destination volume. Probe streams and duration, decode the first and last frames, and check timestamp continuity and A/V offsets. Fully decode test outputs in CI. Atomically rename only verified files, then update the manifest. Leave failed exports retryable.

## Performance and memory

Let **N** be utterances, **D** embedding dimensions, **W** the maximum eligible ends per start, **M** the retained shortlist size, and **K** the requested clip count.

| Work | Implementation and cost |
| --- | --- |
| Audio and video | Stream audio through a bounded buffer. Decode full-resolution video only for shortlisted inspections and selected renders. Measure seek overhead on long groups of pictures. |
| Topic and quality features | Build prefix sums of speech time, word count, confidence, and embedding vectors in O(ND). Compute interval totals by subtraction. Use float32 vectors and int64 timestamps. |
| Candidate scoring | Enumerate at most O(NW) pairs. Score cheap scalar features first. Compute vector features in fixed-size batches for survivors. Cap pathological groups of tiny fragments by retaining strong boundaries per time bucket. |
| Diversity | Update each candidate's maximum similarity to the selected set with one matrix-vector product per pick, O(KMD). Avoid an all-pairs similarity matrix. |
| Control flow | Keep repair rules, error handling, and final selection in straightforward loops. Vectorize dense arithmetic where profiling shows a gain. |

For 10,000 utterances, one 384-wide float32 matrix occupies about 14.6 MiB. A dense 10,000 × 10,000 float32 similarity matrix would occupy about 381 MiB. Budget separately for prefix sums, model weights, work buffers, and native processes.

Load each model once per job and release it before the next heavy stage on low-memory systems. Limit the combined thread budget for FFmpeg, BLAS, ONNX Runtime, and CTranslate2. Default to one active render. Increase batching or concurrency only when throughput improves within memory limits. On GPU exhaustion, halve the batch size, then retry on CPU and report the change.

## Reliability and privacy

- **Resume by stage.** Cache by source identity, stream IDs, stage settings, upstream artifact hashes, and model revisions. Use size and modification time for quick checks and a streaming content hash for durable reuse. Invalidate downstream stages only. Use per-job locks and atomic checkpoints.
- **Constrain media handling.** Accept local files, restrict decoder protocols, pass subprocess argument arrays, and disallow arbitrary user filter graphs. Set timeouts, bound diagnostic output, and preflight free space. Reject output paths that could overwrite the source.
- **Recover predictably.** On cancellation, stop child processes, remove partial outputs, and preserve validated work. Distinguish invalid inputs, missing models, no suitable clips, partial export, and fatal errors in the CLI and machine-readable report.
- **Minimize retained data.** Keep transcript text out of ordinary logs. Offer temporary analysis storage, explicit cache removal, and an offline mode that fails early with a list of missing assets. Never remove source media or user exports during cleanup.

## Windows and Linux installers

Build separate x86-64 CPU packages on native runners using [PyInstaller one-folder mode](https://pyinstaller.org/en/stable/operating-mode.html). This includes a Python runtime and avoids unpacking a large executable on every launch. Keep optional GPU components and model weights separate. Users should need neither a Python installation nor a compiler.

| Target | Planned artifact | Installation and removal |
| --- | --- | --- |
| Windows 11 x64 | Signed `shortvideogenerator-<version>-win-x64-setup.exe` built with [Inno Setup](https://jrsoftware.org/isinfo.php) | Default to per-user installation under LocalAppData. Offer a user PATH entry, silent installation, and an Apps uninstaller. Upgrade in place and remove only PATH entries the installer added. |
| Ubuntu 24.04 and Debian 12 x86-64 | Signed release containing `shortvideogenerator_<version>_amd64.deb` built with [nFPM](https://nfpm.goreleaser.com/) | Install via APT from the local package. Put private runtime files under `/opt/shortvideogenerator` and a launcher in `/usr/bin`. Remove through APT. |
| Fedora x86-64 | Signed `shortvideogenerator-<version>-1.x86_64.rpm` built with nFPM | Install and remove via DNF. Use the same layout and test against the supported Fedora release named in each release matrix. |

### Release process

1. Lock dependencies and hashes for each platform. Build Linux bundles on the oldest supported compatible glibc baseline, splitting builds if required. Test native libraries, tokenizer assets, ONNX models, and imports in the frozen application.
2. Ship a pinned, audited FFmpeg and ffprobe pair in the application directory. Check included codecs, filters, fonts, PyAV libraries, and model redistribution terms. Record build flags and supply notices and corresponding source where required by the [FFmpeg licensing guidance](https://ffmpeg.org/legal.html). Block distribution of unreviewed builds.
3. Offer a first-run model download with sizes, revisions, and SHA-256 verification against a signed manifest. Support a separate offline model pack. Store models in the user's cache and keep them across upgrades. Provide explicit removal on uninstall or through a cache command.
4. Sign and timestamp Windows binaries and setup, sign RPMs, and publish signed checksums, a software bill of materials, and release notes on GitHub Releases. Keep signing credentials restricted to the protected release job.
5. Test clean install, upgrade, offline model import, a sample export, rollback to the previous package, and uninstall in fresh machines without Python or external FFmpeg. Cover paths with spaces and non-ASCII text. Verify that unrelated PATH entries, settings, and exports survive removal.

## How to measure success

All targets below are provisional release criteria. No benchmark results are claimed.

**Editorial evaluation.** Build a rights-cleared set of at least 30 recordings across interviews, talks, demonstrations, and difficult material such as interruptions, bad audio, and passages with no good cuts. Split by source and speaker before tuning. Annotate complete ideas, acceptable boundary ranges, essential qualifications, and examples to reject.

Give two independent reviewers randomized clips without source context. Ask each reviewer to state the subject and takeaway, then score completeness, natural boundaries, and readability. Next, show the surrounding source and check for changed meaning or missing caveats. Resolve disagreements and report results by genre, including failures and abstentions.

| Gate | Initial target |
| --- | --- |
| Self-contained clips | At least 90% of automatic exports pass the blind review. Report counts and confidence intervals by source. |
| Faithfulness | Zero confirmed meaning reversals or missing critical qualifications on the held-out set. Investigate every failure. |
| Coverage | At least one accepted export on 80% of eligible recordings. Report recall of distinct annotated ideas up to the requested count so abstaining cannot inflate precision. |
| Boundaries and diversity | No temporal overlap, fewer than 5% near-duplicates, and at least 95% of accepted cuts free of clipped speech. |
| Media correctness | All test exports decode. On marked fixtures, boundary error is at most one output frame and added A/V offset is at most 40 ms. |

**Performance evaluation.** Use a fixed 60-minute 1080p30 interview and five 40-second outputs on a documented eight-core x86-64 CPU with 16 GiB RAM and an SSD. Measure cold and warm runs separately, excluding model download. Start with a budget of 30 minutes for uncached analysis, 4 GiB combined peak resident memory, and 5 seconds to rerank a loaded plan. Measure rendering separately in output frames per second. Publish hardware, versions, thread counts, stage timings, peak memory, and disk usage alongside quality results. Revisit budgets after the first prototype.

**Regression suite.** Compare against fixed-length and pause-only cuts on the same recordings. Test timestamp conversion, overlap merging, score calculations against a scalar reference, and deterministic selection with synthetic fixtures. Include variable frame rates, long keyframe intervals, delayed audio, rotated phone footage, multiple tracks, missing speech, corrupt files, low disk space, cancellation, and CPU fallback. Run a small offline export test on both operating systems for every release candidate.

## Delivery plan

| Milestone | Exit condition |
| --- | --- |
| 1. Timeline and baseline | Probe a local file, import timed captions, export one manually specified interval, and pass synthetic A/V synchronization tests on both platforms. |
| 2. Speech and recovery | Produce a timed transcript from a one-hour recording with bounded audio buffers. Resume after an interruption without duplicate words. |
| 3. Editorial selection | Generate a reviewable plan, handle the workshop example and rejection cases, and compare blind ratings with both baselines. |
| 4. Production output | Render verified vertical and source-layout clips with captions, enforce exclusions, and rerender edited plans without retranscription. |
| 5. Packaging and release | Pass editorial, performance, and clean-machine installer checks. Publish signed artifacts and measured limitations. |

Defer automatic speaker tracking, visual-only story detection, additional languages, and optional language-model review until the baseline identifies specific errors they can fix. Evaluate each addition against the same held-out recordings, runtime, memory, and download size.
