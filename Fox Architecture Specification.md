# Fox Architecture Specification
version: 2.0.0
status: Locked

---

# 1. Purpose

This document defines the **Fox v2.0.0 architecture**, the “HOW” that satisfies the Fox System Requirements (SR‑001 → SR‑029).  
Fox introduces **Versioned Reproducible Environments (VREs)** for the engine layer while preserving the **registry** for models and user‑managed nodes.

---

# 2. Architectural Principles

Fox is built on four pillars:

1. **Determinism** (SR‑001, SR‑010)  
2. **Canonical/Sandbox Separation** (SR‑002)  
3. **Explicit Metadata, No Inference** (SR‑004, SR‑006, SR‑014, SR‑022)  
4. **Versioned Reproducible Environments (VREs)** for engine‑level stability  

---

# 3. Versioned Reproducible Environments (VREs)

## 3.1 Definition  
A **VRE** is a frozen, self‑describing directory tree containing:

- ComfyUI source at a pinned commit  
- ComfyUI‑Manager source at a pinned commit  
- Engine‑level configuration (security, model paths)  
- Python dependency manifest  
- VRE manifest (commits, hashes, provenance)  
- Integrity hash of the entire tree  

**Justification:** SR‑001, SR‑004, SR‑006, SR‑010, SR‑013, SR‑014.

## 3.2 Scope  
VREs cover **engine‑level components only**:

- ComfyUI  
- ComfyUI‑Manager  
- Developer‑curated baseline nodes (optional)  
- Engine configuration  
- Python dependencies  

VREs do **not** include:

- Models  
- User‑installed nodes  
- Registry metadata  

**Justification:** SR‑004, SR‑007, SR‑021, SR‑023.

## 3.3 Storage  
VREs reside in:

- Kaggle datasets, or  
- Git‑backed storage  

**Justification:** SR‑002, SR‑009.

## 3.4 Loading  
At startup, Fox:

1. Downloads/unpacks the selected VRE into `/kaggle/temp/fox_vre`.  
2. Verifies integrity via hash.  
3. Installs Python dependencies from the VRE manifest.  
4. Applies engine configuration.  

**Justification:** SR‑001, SR‑010, SR‑013.

---

# 4. Registry Architecture

Fox preserves the Bogey registry unchanged.

## 4.1 Purpose  
The registry tracks **dynamic, user‑managed artifacts**:

- Models  
- User‑installed nodes  
- Manager‑ingested artifacts  

**Justification:** SR‑004, SR‑007, SR‑008, SR‑021.

## 4.2 Storage  
Registry persists in `/kaggle/working`.

**Justification:** SR‑008.

## 4.3 Model Rules  
Models:

- Reside in canonical dataset storage  
- Are symlinked into ComfyUI directories  
- Are hash‑verified  
- Are declared explicitly in registry entries  

**Justification:** SR‑002, SR‑005, SR‑009, SR‑013.

## 4.4 Node Rules  
User‑installed nodes:

- Are ingested via Manager  
- Are recorded in the registry  
- Are not part of the VRE  
- Are treated as dynamic artifacts  

**Justification:** SR‑004, SR‑007, SR‑021, SR‑023.

---

# 5. Storage & Path Rules

Fox enforces:

- No large files in `/kaggle/working` (SR‑002)  
- Large downloads → `/kaggle/temp` (SR‑002)  
- Persistent artifacts → datasets (SR‑009)  
- Deterministic, single‑level directory structures (SR‑003)  
- No recursive scanning (SR‑003, SR‑015)  
- Symlink‑only population of ComfyUI model dirs (SR‑005)  
- No filesystem inference (SR‑006, SR‑014)

---

# 6. Recovery & Reconstruction

Fox performs deterministic reconstruction:

- Single‑pass recovery (SR‑016)  
- Tombstones respected (SR‑012)  
- Missing canonical artifacts are fatal (SR‑011)  
- No inference of missing data (SR‑006, SR‑014)  
- Structured JSON‑lines logs (SR‑017)

---

# 7. Exposure Subsystem

Fox provides an implementation‑agnostic exposure subsystem:

- Configurable modes: `none`, `ngrok` (SR‑027)  
- Secrets via Kaggle Secrets only (SR‑028)  
- Tunneling optional; failures do not block local access (SR‑026)  
- Final clickthrough URL emitted last (SR‑029)

---

# 8. Operational Rules

Fox enforces:

- GPU‑off path exits cleanly (SR‑001)  
- GPU‑on path launches ComfyUI reliably (SR‑001)  
- All failures reported clearly (SR‑017)  
- All downloads explicit and hash‑verified (SR‑013, SR‑020)  
- No auto‑updates (SR‑023)  
- No inference‑based acquisition (SR‑022)  
- No environment magic (SR‑024)  
- Disk‑pressure warnings (SR‑019)

---

# 9. Security Model

Fox uses ComfyUI’s security model:

- Restricted file operations  
- Manager‑mediated privileged actions  
- No secrets logged or written (SR‑028)

---

# 10. Deterministic Startup & Run‑All Safety

Fox guarantees:

- Fresh session + Run‑All → identical environment (SR‑001)  
- Deterministic reconstruction from VRE + registry (SR‑010)  
- Deterministic final URL emission (SR‑029)

---

# 11. Summary

Fox v2.0.0 integrates VREs for engine determinism while preserving the registry for dynamic artifacts.  
All SR‑001 → SR‑029 requirements are satisfied explicitly and directly.
