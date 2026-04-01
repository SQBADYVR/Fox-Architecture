# Fox System Requirements Specification
version: 2.0.0
status: Locked

---

# 1. Introduction

This document defines the system‑level requirements for **Fox v2.0.0**, the deterministic, reproducible, dataset‑driven artifact lifecycle engine that succeeds Bogey while preserving all Bogey requirements exactly.

Fox’s requirements are expressed as **SR‑xxx** items and are implementation‑agnostic, testable, and drift‑proof.

---

# 2. Fox v2.0.0 System Requirements (SR‑001 → SR‑029)

## SR‑001 — Deterministic Startup  
Fox shall start deterministically from canonical storage and produce the same environment on every run.

## SR‑002 — Canonical/Sandbox Separation  
Canonical artifacts shall reside in the dataset; the sandbox shall be reconstructable and disposable.

## SR‑003 — No Recursive Scanning  
Fox shall not recursively scan directories to discover models, nodes, or workflows.

## SR‑004 — Explicit Artifact Declaration  
All artifacts shall be explicitly declared via registry, manifest, or user‑initiated Manager download.

## SR‑005 — Symlink‑Only Population  
ComfyUI directories shall be populated using symlinks only; no large binaries may be copied into the sandbox.

## SR‑006 — No Filesystem Inference  
Fox shall not infer meaning from filenames or directory structure; all metadata shall be explicit.

## SR‑007 — Registry Metadata Only  
The registry shall contain metadata only, not binaries.

## SR‑008 — Registry Persistence  
The registry shall persist across sessions in /kaggle/working.

## SR‑009 — Canonical Is Authoritative  
Canonical dataset contents shall be the authoritative source of truth for all artifacts.

## SR‑010 — Deterministic Reconstruction  
Fox shall reconstruct the sandbox deterministically from canonical storage on every startup.

## SR‑011 — No Resurrection Without Data  
Missing canonical artifacts shall be fatal; Fox shall not guess or recreate missing data.

## SR‑012 — Tombstone Preservation  
Deleted artifacts shall not be resurrected unless explicitly re‑added.

## SR‑013 — Hash Verification  
Fox shall compute and verify hashes for all canonical and ingested artifacts.

## SR‑014 — No Filesystem‑Driven Behavior  
Fox shall not change behavior based on what happens to be present in the sandbox.

## SR‑015 — No Recursive Model Discovery  
Fox shall not search for models or nodes beyond explicitly declared paths.

## SR‑016 — Single‑Pass Recovery  
Recovery shall run once per startup; a second trigger indicates corruption and shall activate the loop‑breaker.

## SR‑017 — Structured Logging  
Fox shall emit structured JSON‑lines logs for all recovery, ingestion, and reconstruction events.

## SR‑018 — Read‑Only Introspection API  
Fox shall expose a read‑only introspection interface (CLI + Python) for status, logs, diffs, and verification.

## SR‑019 — Disk‑Pressure Warnings  
Fox shall emit warnings when /kaggle/working exceeds 90% (soft) and 95% (hard) of quota.

## SR‑020 — Canonical Upstream Acquisition  
Fox may download canonical artifacts from user‑declared upstreams; these downloads shall be explicit, logged, and hash‑verified.

## SR‑021 — Manager‑Driven Ingestion  
Fox shall ingest artifacts downloaded by ComfyUI‑Manager when initiated explicitly by the user.

## SR‑022 — No Inference‑Based Acquisition  
Fox shall not perform workflow‑driven downloads, dependency resolution, or any inference‑based acquisition.

## SR‑023 — No Automatic Updates  
Fox shall not detect or install updates to models or nodes.

## SR‑024 — No Environment Automation  
Fox shall not install dependencies, repair environments, or bootstrap ComfyUI outside deterministic reconstruction.

## SR‑025 — Exposure Subsystem  
Fox shall provide an implementation‑agnostic exposure subsystem that can map a local TCP/HTTP service (`host`, `port`) to a user‑reachable URL when configured to do so.

## SR‑026 — Optional Tunneling Behavior  
When GPU is enabled and an exposure mechanism is configured, Fox shall attempt to establish an external endpoint for the ComfyUI HTTP service.

## SR‑027 — Configurable Exposure Modes  
Fox shall allow the exposure behavior to be selected via configuration, with at least a local‑only mode and a tunneling mode.

## SR‑028 — Secret Handling for Exposure  
Any credentials required by the exposure subsystem shall be supplied only via environment variables or external secret stores, and never logged or written to disk.

## SR‑029 — Final Clickthrough URL Emission  
Fox shall emit the final, user‑reachable clickthrough URL as the last line of console output after successful startup.

---

# 3. Summary

Fox v2.0.0 preserves all Bogey v1.6.0 system requirements exactly.  
This document defines the complete, locked, testable requirements for Fox v2.0.0.
