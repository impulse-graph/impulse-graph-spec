# Formal Specification: Impulse-Graph C-ABI Binary Snapshot Format

* **Specification Version**: 0.10.0 (SemVer, pre-1.0 stabilization release)
* **Document Status**: Standard Reference Specification
* **Byte Order**: Little-Endian (`LE`, IEEE 754 & x86-64 / ARM64 Native)
* **Memory Alignment**: 128-Byte SIMD / GPU Boundary (`(len + 127) & ~127`) & 4KB OS Page Boundary (`(offset + 4095) & ~4095`)
* **Integrity Validation**: SHA-256 Checksum (32 Bytes, calculated over payload) & Ed25519 Cryptographic Signature Block

---

## 1. Specification Overview & Modular Design Principles

This document defines the formal binary protocol specification for the **Impulse-Graph C-ABI Binary Snapshot Format (Version 0.10.0)**.

The format is organized into **4KB OS page-aligned physical blocks**, structured to support **single-pass S3/cloud streaming uploads**, **$O(1)$ zero-copy `mmap` range loading**, and **AVX-512 / GPU SIMD vectorization**.

### Physical File Layout Overview

```text
┌───────────────────────────────────────────────────────────────────────────────────┐
│ SECTION 1: Snapshot Header (4KB Page 0, Offset 0x0000)                             │
│   ├── Magic ("IMPS"), Version (0x000A), DataOffset (4096)                          │
│   └── GlobalRequiredFeatures, SnapshotUUID, HeaderChecksum, IndexCount            │
├───────────────────────────────────────────────────────────────────────────────────┤
│ SECTION 2: Catalog & Directory Table (4KB Page 1, Offset 0x1000)                  │
│   ├── 1. String Table (Shared Null-Terminated UTF-8 String Pool Blob)              │
│   ├── 2. Domain Catalog Table (Fixed 32B Entries + 44B Node Attr Descriptors)     │
│   ├── 3. Sorted Relation Directory Table (Fixed 128B Entries + 44B Attr Descr.)   │
│   └── 4. Secondary Index Directory Table (Fixed 64B Index Descriptors)            │
├───────────────────────────────────────────────────────────────────────────────────┤
│ NODE DOMAIN BLOCKS [OPTIONAL, 4KB Aligned]                                        │
│   ├── Node Validity Bitmaps (128B Aligned, Nullable Domain Attributes)            │
│   ├── Node Fixed-width SoA Attribute Arrays (128B Aligned, K = NodeCount)         │
│   └── Node Var-length Attribute Offsets & Data Blobs (128B Aligned)               │
├───────────────────────────────────────────────────────────────────────────────────┤
│ RELATION BLOCK 1 [MANDATORY, 4KB Aligned]                                         │
│   ├── csrRowOffsets Array (128B Aligned, uint32/uint64)                           │
│   ├── csrColumnIndices Stream (128B Aligned, RAW 0x00 Encoding)                   │
│   ├── cscRowOffsets / cscColumnIndices Arrays (Optional Transpose, 128B Aligned)  │
│   ├── Edge Fixed-width SoA Attribute Arrays (128B Aligned, K = EdgeCount)         │
│   └── Edge Var-length Attribute Offsets & Data Blobs (128B Aligned)               │
├───────────────────────────────────────────────────────────────────────────────────┤
│ RELATION BLOCK 2 [MANDATORY, 4KB Aligned]                                         │
│   └── (Contiguous 128B aligned topology & attribute array sequence)               │
├───────────────────────────────────────────────────────────────────────────────────┤
│ SECTION 4: SECONDARY INDEX & KEY CATALOG BLOCKS [OPTIONAL, 128B Aligned]          │
│   ├── Minimal Perfect Hash Function (MPHF) or Sorted Array Indices                 │
│   └── (O(1) / O(log N) mapping of external string/int keys to dense Node IDs)     │
├───────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER BLOCK [EOF, 4KB Aligned]                                                   │
│   ├── Unified UTF-8 Key/Value Custom Metadata Stream (Unlimited multi-map)         │
│   ├── Final Catalog & Relation Directory Table Copy (S3 Cloud Range Reader Copy)  │
│   ├── SHA-256 Payload Checksum & Ed25519 Cryptographic Signature Block            │
│   └── 16-Byte Footer Trailer (footer_length [u64] + version [u32] + "IMPS" [u32]) │
└───────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Section 1: Snapshot Header Layout (Fixed 4KB Page 0 Baseline)

The snapshot header occupies byte offset `0x00000000` (Page 0). It contains a **66-byte active baseline** inside a fixed 4096-byte page (`DataOffset = 4096`).

### Header Byte Offset Table

| Byte Offset | Field Name | C-ABI Type | Size | Default / Constant | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0x0000` – `0x0003` | `Magic` | `uint32_t` | 4 Bytes | `0x494D5053` (`"IMPS"`) | Magic constant identifying Impulse-Graph binary snapshot file. |
| `0x0004` – `0x0005` | `Version` | `uint16_t` | 2 Bytes | `0x000A` (`10`) | Protocol specification version number (v0.10.0 packed `0x000A`). |
| `0x0006` – `0x0009` | `DataOffset` | `uint32_t` | 4 Bytes | `4096` (`0x00001000`) | Fixed constant (`4096`). Section 2 always starts at byte 4096 (Page 1). |
| `0x000A` – `0x000B` | `DomainCount` | `uint16_t` | 2 Bytes | Variable | Total number of node domains in the catalog (up to 65,536). |
| `0x000C` – `0x000D` | `RelationCount` | `uint16_t` | 2 Bytes | Variable | Total number of relations in the matrix (up to 65,536). |
| `0x000E` – `0x0015` | `TimestampMs` | `uint64_t` | 8 Bytes | Epoch Milliseconds | Unix epoch timestamp (milliseconds) when snapshot was created. |
| `0x0016` – `0x001D` | `GlobalRequiredFeatures` | `uint64_t` | 8 Bytes | Bitmask | **Global Feature-in-Use Bitmask** (64-bit feature flags). |
| `0x001E` – `0x0025` | `FooterDirectoryOffset` | `uint64_t` | 8 Bytes | Absolute File Offset | File offset to Footer Directory Table (`0` if Page 1 directory is used). |
| `0x0026` – `0x002D` | `FooterDirectoryBytes` | `uint64_t` | 8 Bytes | Byte Size | Byte size of Footer Directory Table (`0` if omitted). |
| `0x002E` – `0x003D` | `SnapshotUUID` | `uint8_t[16]` | 16 Bytes | Random Binary UUID | Unique 128-bit Binary UUID for this snapshot build artifact. |
| `0x003E` – `0x003F` | `HeaderChecksum` | `uint16_t` | 2 Bytes | CRC-16-CCITT | Fast CRC-16 checksum calculated over bytes `0x0000..0x003D`. |
| `0x0040` – `0x0041` | `IndexCount` | `uint16_t` | 2 Bytes | Variable | Total number of secondary indices in Section 2.6 (up to 65,536). |
| `0x0042` – `0x0FFF` | `ReservedPadding` | `uint8_t[4030]` | 4030 Bytes | `0x00 ...` | **Reserved Header Expansion Padding** (Aligns Header to 4KB boundary). |

---

## 3. Section 2: Catalog, String Table & Directory Table Layout

Begins at byte offset `DataOffset` (byte 4096). Contains the **Shared String Table**, node domain definitions (with inline node attribute descriptors), the **Relation Directory Table** (with inline edge attribute descriptors), and the **Secondary Index Directory Table**.

### 3.1 Shared String Table (String Pool Heap)
Begins at byte offset `DataOffset` (4096):
* `StringTableBytes` (`uint32_t`, 4B): Total byte size of string pool blob.
* `StringPool` (`byte[StringTableBytes]`): Contiguous null-terminated UTF-8 byte stream starting with `\0` at offset `0`.
  - String offset `0` corresponds to empty string `""`.
  - All domain names, relation names, and attribute names store a 32-bit `name_offset` pointing directly to their null-terminated UTF-8 byte stream in this pool.

### 3.2 Domain Catalog Table (Fixed 32 Bytes per Domain + Inline Attribute Descriptors)
Begins immediately after String Table, aligned to a 128-byte boundary. Contains `DomainCount` domain entries. Each **32-byte** `DomainCatalogEntry` is followed immediately by `AttrCount` fixed **44-byte** `AttributeDescriptor` entries (defined in §3.4) describing the Structure-of-Arrays (SoA) node attributes belonging to that domain:

| Byte Offset | Field Name | C-ABI Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x0000` – `0x0001` | `DomainID` | `uint16_t` | 2 Bytes | Zero-indexed domain identifier (`0`..`DomainCount - 1`). |
| `0x0002` | `KeyType` | `uint8_t` | 1 Byte | Domain key primitive type enum (`0x01` = INT8..`0x0C` = UUID128). |
| `0x0003` | `Reserved1` | `uint8_t` | 1 Byte | `0x00` alignment padding. |
| `0x0004` – `0x0007` | `NameOffset` | `uint32_t` | 4 Bytes | 0-indexed byte offset into String Table (points to null-terminated string, e.g., `"User\0"`). |
| `0x0008` – `0x000F` | `NodeCount` | `uint64_t` | 8 Bytes | Total number of nodes $N$ in this domain. |
| `0x0010` – `0x0011` | `AttrCount` | `uint16_t` | 2 Bytes | Number of node attributes defined for this domain (`0`..`65,535`). Followed inline by `AttrCount × 44B` `AttributeDescriptor` records. |
| `0x0012` – `0x0013` | `KeyAttrIndex` | `uint16_t` | 2 Bytes | 0-indexed domain attribute index holding the primary key column (`0`..`AttrCount - 1`), or `0xFFFF` if no external key attribute column is stored. |
| `0x0014` – `0x001F` | `Reserved2` | `uint8_t[12]` | 12 Bytes | `0x00` reserved expansion padding (pads `DomainCatalogEntry` to 32 bytes). |

#### 3.2.1 Legacy `v0.9.0` (`0x0009`) Domain Catalog Backwards Compatibility
When opening a legacy `v0.9.0` snapshot (`Header.Version == 0x0009`), each entry in Section 2.2 consists only of the first **16 bytes** (`DomainID` through `NodeCount`, with byte `0x0003` reserved as `0x00`) and zero inline `AttributeDescriptor` records. Compliant dual-version readers synthesize `AttrCount = 0` and `KeyAttrIndex = 0xFFFF` when parsing `0x0009` domain catalog entries.

### 3.3 Relation Directory Table (Fixed 128 Bytes per Relation + Inline Attribute Descriptors)
Begins immediately after the Domain Catalog Table (and all inline domain `AttributeDescriptor` records), aligned to a 128-byte boundary. Contains `RelationCount` relation descriptors, **sorted primary by `SrcDomainID` and secondary by `TgtDomainID`**:

| Byte Offset | Field Name | C-ABI Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x0000` – `0x0001` | `RelationID` | `uint16_t` | 2 Bytes | Zero-indexed relation identifier (`0`..`RelationCount - 1`). |
| `0x0002` – `0x0003` | `SrcDomainID` | `uint16_t` | 2 Bytes | Domain ID of source nodes. |
| `0x0004` – `0x0005` | `TgtDomainID` | `uint16_t` | 2 Bytes | Domain ID of target nodes. |
| `0x0006` | `EncodingID` | `uint8_t` | 1 Byte | Topology encoding enum (`0x00` = `ENCODING_RAW`, `0x01` = `ZSTD`). |
| `0x0007` | `NodeIDWidth` | `uint8_t` | 1 Byte | Byte width of target node IDs (`0x02` = `uint16_t`, `0x04` = `uint32_t`, `0x08` = `uint64_t`). |
| `0x0008` | `EdgeIndexWidth` | `uint8_t` | 1 Byte | Byte width of CSR row offsets (`0x04` = `uint32_t`, `0x08` = `uint64_t`). |
| `0x0009` – `0x000B` | `Reserved1` | `uint8_t[3]` | 3 Bytes | `0x00` alignment padding. |
| `0x000C` – `0x000F` | `NameOffset` | `uint32_t` | 4 Bytes | 0-indexed byte offset into String Table (points to null-terminated string, e.g., `"FOLLOWS\0"`). |
| `0x0010` – `0x0017` | `NodeCount` | `uint64_t` | 8 Bytes | Number of source nodes ($N$) in relation matrix. |
| `0x0018` – `0x001F` | `EdgeCount` | `uint64_t` | 8 Bytes | Total number of directed edges ($E$) in relation matrix. |
| `0x0020` – `0x0027` | `SectionFeatures` | `uint64_t` | 8 Bytes | Per-relation feature bitmask (bit 0 = CSC, bit 1 = weighted, bit 2 = virtual relation, bits 3..4 = multiplicity). |
| `0x0028` – `0x002F` | `CsrRowOffOffset` | `uint64_t` | 8 Bytes | Absolute file offset to `csrRowOffsets` array (128B aligned; `0` if Virtual or `M:1`/`1:1`). |
| `0x0030` – `0x0037` | `CsrRowOffBytes` | `uint64_t` | 8 Bytes | Byte size of `csrRowOffsets` array ($= (N + 1) \times \text{EdgeIndexWidth}$; `0` if Virtual or `M:1`/`1:1`). |
| `0x0038` – `0x003F` | `CsrColIdxOffset` | `uint64_t` | 8 Bytes | Absolute file offset to `csrColumnIndices` array (128B aligned; `0` if Virtual). |
| `0x0040` – `0x0047` | `CsrColIdxBytes` | `uint64_t` | 8 Bytes | Byte size of `csrColumnIndices` array ($= E \times \text{NodeIDWidth}$; `0` if Virtual). |
| `0x0048` – `0x004F` | `CscRowOffOffset` | `uint64_t` | 8 Bytes | Absolute file offset to optional `cscRowOffsets` array (`0` if omitted, Virtual, or `1:M`/`1:1`). |
| `0x0050` – `0x0057` | `CscRowOffBytes` | `uint64_t` | 8 Bytes | Byte size of `cscRowOffsets` array (`0` if omitted, Virtual, or `1:M`/`1:1`). |
| `0x0058` – `0x005F` | `CscColIdxOffset` | `uint64_t` | 8 Bytes | Absolute file offset to optional `cscColumnIndices` array (`0` if omitted or Virtual). |
| `0x0060` – `0x0067` | `CscColIdxBytes` | `uint64_t` | 8 Bytes | Byte size of `cscColumnIndices` array (`0` if omitted or Virtual). |
| `0x0068` – `0x0069` | `AttrCount` | `uint16_t` | 2 Bytes | Number of edge attributes defined for this relation (`0` if Virtual). |

#### 3.3.2 Virtual Super-Relation C-ABI Payload (`Reserved2` Overload & Overflow Rules)

When `IMP_REL_FEATURE_VIRTUAL` (`Bit 2`) is enabled in `SectionFeatures`:
* **Inline Fast Path ($1 \le \text{component\_count} \le 10$)**:
  Bytes `0x006A` – `0x007F` (22 bytes) in the `RelationDirectoryEntry` are overloaded to store the constituent relation payload directly inside the fixed 128-byte entry (zero extra file reads or memory allocations):

```c
struct ImpulseVirtualRelationPayload {
    uint16_t component_count;    // Number of constituent physical relation IDs (1 <= C <= 10)
    uint16_t component_ids[10];  // Inline array of constituent physical RelationIDs (padded with 0x0000)
};
```

* **Overflow Extended Path ($\text{component\_count} > 10$, up to 65,536)**:
  For large virtual relations composed of more than 10 physical relations:
  1. `component_ids[0]` is set to `0xFFFF` (Overflow Sentinel Flag).
  2. `CsrColIdxOffset` (8-byte `uint64_t`) stores a 128B-aligned absolute file offset to an off-heap array of `uint16_t component_ids[component_count]`.
  3. `CsrColIdxBytes` stores the byte size ($= \text{component\_count} \times 2$).
* **Maximum Theoretical Capacity**: Up to **65,536 physical relations** per virtual super-relation (matching the overall `.imps` relation limit).

---

#### 3.3.3 Per-Relation Feature Bitmask (`SectionFeatures` 64-bit Layout)

The `SectionFeatures` field defines C-ABI flags and structural contracts for topology storage:

```c
#define IMP_REL_FEATURE_CSC          (1ULL << 0) // Bit 0: CSC Transpose Index Present
#define IMP_REL_FEATURE_WEIGHTED     (1ULL << 1) // Bit 1: Edge Weights Present
#define IMP_REL_FEATURE_VIRTUAL      (1ULL << 2) // Bit 2: Virtual Super-Relation (No physical arrays on disk)
#define IMP_REL_FEATURE_HAS_COO      (1ULL << 8)  // Bit 8: COO Edge-List Present (Spec v0.11.0+)
#define IMP_REL_FEATURE_COO_EDGE_IDS (1ULL << 9)  // Bit 9: Explicit COO Canonical Edge ID Array Present (Spec v0.11.0+)
#define IMP_REL_FEATURE_CSC_EDGE_IDS (1ULL << 10) // Bit 10: Explicit CSC-to-CSR Canonical Edge ID Array Present (Spec v0.11.0+; C-ABI alias: IMPULSE_SECTION_FEAT_CSC_EDGE_IDS)

// Multiplicity Bitmask (Bits 3..4)
#define IMP_REL_CARDINALITY_MASK     (3ULL << 3) // Bitmask for relation multiplicity (Bits 3..4)
#define IMP_REL_CARDINALITY_M_N      (0ULL << 3) // Many-to-Many (Default full CSR/CSC layout)
#define IMP_REL_CARDINALITY_M_1      (1ULL << 3) // Many-to-One  (Flat target array, CsrRowOffBytes = 0)
#define IMP_REL_CARDINALITY_1_M      (2ULL << 3) // One-to-Many  (Forward CSR, reverse flat CSC array)
#define IMP_REL_CARDINALITY_1_1      (3ULL << 3) // One-to-One   (Flat bi-directional direct arrays)
```

---

#### 3.3.4 Format v0.11 (`0x000B`) Extensions: Domain `DenseIdWidth` & 192-Byte Relation Directory Entry (COO)

In `.imps` **v0.11 (`header.version == 0x000B`)**:

1. **Per-Domain Dense ID Width (`DomainCatalogEntry` byte `0x03`, 32B unchanged)**:
   - Byte `0x03` (`Reserved1` in v0.10) is `uint8_t DenseIdWidth` $\in \{2, 4, 8\}$ (`0` falls back to `RelationDirectoryEntry.NodeIdWidth` for v0.10 compatibility).
   - Every topology array inherits its element width strictly from its domain: `csr_col_idx` and `coo_tgt` use `tgt_domain.DenseIdWidth`; `csc_col_idx` and `coo_src` use `src_domain.DenseIdWidth`.
2. **192-Byte `RelationDirectoryEntry` (`impulse_relation_directory_entry_v0_11_t`)**:
   - Bytes `0x00..0x7F` (128 bytes) are bitwise identical to v0.10.
   - Bytes `0x80..0xBF` (64 bytes) append the COO descriptor block:

| Byte Offset | Field Name | C-ABI Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x0080` – `0x0087` | `CooSrcOffset` | `uint64_t` | 8 Bytes | 128B-aligned absolute file offset to COO source node ID array (`0` if COO absent). |
| `0x0088` – `0x008F` | `CooSrcBytes` | `uint64_t` | 8 Bytes | Byte size (`EdgeCount * src_domain.DenseIdWidth`). |
| `0x0090` – `0x0097` | `CooTgtOffset` | `uint64_t` | 8 Bytes | 128B-aligned absolute file offset to COO target node ID array (`0` if COO absent). |
| `0x0098` – `0x009F` | `CooTgtBytes` | `uint64_t` | 8 Bytes | Byte size (`EdgeCount * tgt_domain.DenseIdWidth`). |
| `0x00A0` – `0x00A7` | `CooEdgeIdOffset` | `uint64_t` | 8 Bytes | Optional 128B-aligned offset to COO canonical edge IDs (`0` $\Rightarrow$ identity $e = i$). |
| `0x00A8` – `0x00AF` | `CooEdgeIdBytes` | `uint64_t` | 8 Bytes | Byte size (`0` when identity, else `EdgeCount * EdgeIndexWidth`). |
| `0x00B0` | `CooOrder` | `uint8_t` | 1 Byte | `0=UNSORTED`, `1=SRC`, `2=SRC_TGT`, `3=TGT`, `4=TGT_SRC`. |
| `0x00B1` – `0x00B7` | `Reserved3` | `uint8_t[7]` | 7 Bytes | Zero-filled (`0x00`). |
| `0x00B8` – `0x00BF` | `CscEdgeIdOffset` | `uint64_t` | 8 Bytes | Optional 128B-aligned absolute file offset to CSC-to-CSR canonical edge IDs (`0` if absent; gated by `IMP_REL_FEATURE_CSC_EDGE_IDS` / `IMPULSE_SECTION_FEAT_CSC_EDGE_IDS` = `0x400`, byte size = `EdgeCount * EdgeIndexWidth`). |

3. **Relaxed Topology Presence Rule**: A non-virtual v0.11 relation with `EdgeCount > 0` MUST include at least one physical layout (`has_csr || has_csc || has_coo`). CSR is no longer mandatory when COO or CSC is present.
4. **Backward Compatibility**: v0.11 writers emit `header.version = 0x000B` (192B relation entries). Readers MUST dispatch on `header.version` to read v0.9 (`0x0009`, 128B), v0.10 (`0x000A`, 128B), and v0.11 (`0x000B`, 192B) seamlessly.

---

### 3.4 Attribute Descriptor Structure (Fixed 44 Bytes)

Every node domain attribute (following a `DomainCatalogEntry` in §3.2) and edge relation attribute (following a `RelationDirectoryEntry` in §3.3) is defined by an identical fixed **44-byte** POD struct (`impulse_attribute_descriptor_v0_10_t`).

* **Node Domain Attributes**: Element cardinality is strictly $K = \text{DomainCatalogEntry.NodeCount}$.
* **Edge Relation Attributes**: Element cardinality is strictly $K = \text{RelationDirectoryEntry.EdgeCount}$.

| Byte Offset | Field Name | C-ABI Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x0000` – `0x0003` | `NameOffset` | `uint32_t` | 4 Bytes | 0-indexed byte offset into String Table (points to null-terminated string, e.g., `"weight\0"`). |
| `0x0004` | `TypeCode` | `uint8_t` | 1 Byte | Base Primitive Type (`Bits 0..6`) + `0x80` Nullability Flag (`Bit 7`). |
| `0x0005` | `Reserved1` | `uint8_t` | 1 Byte | For `DECIMAL64` (`0x15`/`0x95`): `scale` $S \in [0, 18]$ ($S \le P$). For `VAR_STRING`/`VAR_BYTES`: bit `0` = 64-bit offsets flag. Otherwise `0x00`. |
| `0x0006` – `0x0007` | `Reserved2` | `uint16_t` | 2 Bytes | For `DECIMAL64` (`0x15`/`0x95`): `precision` $P \in [1, 18]$. Otherwise `0x0000`. |
| `0x0008` – `0x000B` | `Dimension` | `uint32_t` | 4 Bytes | Element dimension $D$ ($1$ for scalar, $D \ge 1$ for fixed vectors, $0$ for variable-length). |
| `0x000C` – `0x0013` | `DataOffset` | `uint64_t` | 8 Bytes | 128B-aligned absolute file offset to attribute data array / payload blob. |
| `0x0014` – `0x001B` | `DataBytes` | `uint64_t` | 8 Bytes | Total byte size of attribute data array / payload blob. |
| `0x001C` – `0x0023` | `OffsetsOffset` | `uint64_t` | 8 Bytes | 128B-aligned absolute file offset to `uint32_t offsets[]` array (`0` for fixed-width). |
| `0x0024` – `0x002B` | `OffsetsBytes` | `uint64_t` | 8 Bytes | Total byte size of `uint32_t offsets[]` array ($= (K + 1) \times 4$; `0` for fixed-width). |

---

## 4. Topology & Attribute Specification

### 4.1 Topology Mechanics & Multiplicity Optimizations

* **Many-to-Many (`IMP_REL_CARDINALITY_M_N`)**: Topology is standard CSR (`csrRowOffsets` + `csrColumnIndices`). Target $k$ of node $i$ is read at `csrColumnIndices[csrRowOffsets[i] + k]`.
* **Many-to-One (`IMP_REL_CARDINALITY_M_1`)**: Every source node has at most 1 target node. `csrRowOffsets` is omitted (`CsrRowOffBytes = 0`). `csrColumnIndices` becomes a flat direct array of length $N$. Target node ID for source node $i$ is read directly at `csrColumnIndices[i]` (where `MAX_UINT` indicates no edge).
* **One-to-Many (`IMP_REL_CARDINALITY_1_M`)**: Forward CSR is standard (`csrRowOffsets` + `csrColumnIndices`). Reverse CSC transpose omits `cscRowOffsets` (`CscRowOffBytes = 0`), storing a flat direct source node ID array in `cscColumnIndices`.
* **One-to-One (`IMP_REL_CARDINALITY_1_1`)**: Both `csrRowOffsets` and `cscRowOffsets` are omitted. Forward and reverse traversals use flat direct arrays in $O(1)$ single-hop dereferences.
* **Virtual Super-Relations (`IMP_REL_FEATURE_VIRTUAL`)**: Contains no physical topology arrays. `ImpulseVM` resolves the relation by expanding traversals over `component_ids[0 .. component_count - 1]` and unioning intermediate bitsets via `OP_SET_UNION` or `OP_CSC_WALK_MULTI`.
* **Optional CSC Transpose**: An incoming transpose index (`cscRowOffsets` + `cscColumnIndices`) may be included for bidirectional traversals.
* **Explicit Reverse Relations**: Reverse relations (e.g. `MEMBER_OF_REVERSE`) are represented explicitly as first-class catalog relations.

### 4.2 Attribute Storage Architecture (Structure of Arrays)

Attributes are partitioned into fixed-length primitives, fixed-width vectors, and variable-length payloads stored in **Structure of Arrays (SoA)** layout.

#### Bitwise Nullability Flag & Base Type Mask
Attribute data types are encoded in an 8-bit field (`uint8_t type_code`):

```c
#define IMPULSE_TYPE_MASK     0x7F  // Bits 0..6: Base Primitive Type (Up to 128 base types)
#define IMPULSE_NULLABLE_FLAG 0x80  // Bit 7: Nullability Flag (1 = Nullable with Validity Bitmap, 0 = Non-Null)

// Bitwise evaluation in C-ABI parsers
uint8_t base_type   = descriptor->type_code & IMPULSE_TYPE_MASK;
bool    is_nullable = (descriptor->type_code & IMPULSE_NULLABLE_FLAG) != 0;
```

* **Non-Nullable (`is_nullable == false`, Bit 7 = 0)**: Zero validity bitmap overhead. 100% of memory is allocated to contiguous data values.
* **Nullable (`is_nullable == true`, Bit 7 = 1)**: A 128-byte aligned **Validity Bitmap** (`uint64_t validity_bitmap[(K + 63) / 64]`) is placed at `DataOffset`. The validity bitmap MUST be strictly padded with `0x00` to the nearest 128-byte boundary. The actual data payload array begins immediately after the padded bitmap, guaranteeing that the data array remains strictly 128-byte aligned for hardware SIMD load instructions. ($1\text{ bit per entity}$, Bit $i=1 \rightarrow$ valid value, Bit $i=0 \rightarrow$ null).

#### Base Data Type Table (`0x00` .. `0x7F` Base Codes):
| Base Code (`0x7F`) | Base Type Name | Non-Null Code | Nullable Code (`0x80`) | Dimension (`dim`) | Memory Layout |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0x01` | `INT8` | `0x01` | `0x81` | $\ge 1$ | $1 \times \text{dim}$ Bytes (`int8_t` / `uint8_t`) |
| `0x02` | `INT16` | `0x02` | `0x82` | $\ge 1$ | $2 \times \text{dim}$ Bytes (`int16_t` / `uint16_t`) |
| `0x03` | `INT32` | `0x03` | `0x83` | $\ge 1$ | $4 \times \text{dim}$ Bytes (`int32_t` / `uint32_t`) |
| `0x04` | `INT64` | `0x04` | `0x84` | $\ge 1$ | $8 \times \text{dim}$ Bytes (`int64_t` / `uint64_t`) |
| `0x05` | `FLOAT16` | `0x05` | `0x85` | $\ge 1$ | $2 \times \text{dim}$ Bytes (bfloat16 / fp16) |
| `0x06` | `FLOAT32` | `0x06` | `0x86` | $\ge 1$ | $4 \times \text{dim}$ Bytes (IEEE 754 float, **edge weights**) |
| `0x07` | `FLOAT64` | `0x07` | `0x87` | $\ge 1$ | $8 \times \text{dim}$ Bytes (IEEE 754 double, high precision) |
| `0x08` | `TIMESTAMP_MS` | `0x08` | `0x88` | $\ge 1$ | $8 \times \text{dim}$ Bytes (uint64 epoch ms) |
| `0x09` | `TIMESTAMP_NS` | `0x09` | `0x89` | $\ge 1$ | $8 \times \text{dim}$ Bytes (uint64 epoch ns) |
| `0x0A` | `FIXED_BYTES` | `0x0A` | `0x8A` | $\ge 1$ | $\text{dim}$ Bytes (dim=16 for UUID, dim=32 for SHA-256) |
| `0x0B` | `VAR_STRING` | `0x0B` | `0x8B` | Ignored (`0`) | Variable UTF-8 (`uint32_t offsets[]` + Data Blob) |
| `0x0C` | `VAR_BYTES` | `0x0C` | `0x8C` | Ignored (`0`) | Variable Binary (`uint32_t offsets[]` + Data Blob) |
| `0x0D` | `INTERVAL_SEC_32` | `0x0D` | `0x8D` | $\ge 1$ | 8 Bytes packed struct (`uint32_t start_sec`, `uint32_t duration_sec`) |
| `0x0E` | `INTERVAL_MS_64` | `0x0E` | `0x8E` | $\ge 1$ | 16 Bytes packed struct (`uint64_t start_ms`, `uint64_t duration_ms`) |
| `0x0F` | `BOOL` | `0x0F` | `0x8F` | $\ge 1$ | 1-bit packed `uint64_t[(K * dim + 63) / 64]` (128B-padded) |
| `0x11` | `UINT8` | `0x11` | `0x91` | $\ge 1$ | $1 \times \text{dim}$ Bytes (unsigned `uint8_t`) |
| `0x12` | `UINT16` | `0x12` | `0x92` | $\ge 1$ | $2 \times \text{dim}$ Bytes (unsigned `uint16_t`) |
| `0x13` | `UINT32` | `0x13` | `0x93` | $\ge 1$ | $4 \times \text{dim}$ Bytes (unsigned `uint32_t`) |
| `0x14` | `UINT64` | `0x14` | `0x94` | $\ge 1$ | $8 \times \text{dim}$ Bytes (unsigned `uint64_t`) |
| `0x15` | `DECIMAL64` | `0x15` | `0x95` | $\ge 1$ | $8 \times \text{dim}$ Bytes (scaled signed `int64_t` $\times 10^S$, `Reserved1 = scale` $0..18$, `Reserved2 = precision` $1..18$, $S \le P$; Parquet `DECIMAL64` layout) |
| `0x16` | `DECIMAL128` *(Reserved)* | `0x16` | `0x96` | $\ge 1$ | Reserved for future 16-byte signed `int128_t` ($19 \le P \le 38$) |

> **Note (`0x10` Reserved & `DECIMAL64` Upfront Validation)**: Base code `0x10` is intentionally reserved to preserve `UINT* = INT* | 0x10` bit symmetry (`0x11`–`0x14`). On `.imps` open (Lifecycle 1), readers MUST validate `1 <= precision <= 18`, `scale <= precision`, and `data_bytes >= K * dim * 8` for every `DECIMAL64` attribute descriptor, failing fast with `IMPULSE_ERR_INVALID_ARGUMENT` on malformed metadata.

---

### 3.4 Section 2.6: Secondary Index Directory Table (Fixed 64 Bytes per Index)
Begins immediately after Relation Directory Table, aligned to a 128-byte boundary. Contains `IndexCount` generic secondary index descriptors:

| Byte Offset | Field Name | C-ABI Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x0000` – `0x0003` | `IndexID` | `uint32_t` | 4 Bytes | Zero-indexed secondary index identifier (`0`..`IndexCount - 1`). |
| `0x0004` – `0x0005` | `DomainID` | `uint16_t` | 2 Bytes | Target Node Domain ID. |
| `0x0006` – `0x0007` | `RelationID` | `uint16_t` | 2 Bytes | Target Relation ID (`0xFFFF` for Node Domain attributes). |
| `0x0008` – `0x0009` | `AttributeIndex` | `uint16_t` | 2 Bytes | 0-indexed Attribute index within target relation or node domain. |
| `0x000A` | `IndexType` | `uint8_t` | 1 Byte | Generic Index Type enum (`0x01` = Permutation, `0x02` = ZoneMap, `0x03` = InvertedBitSet, `0x04` = MPHF, `0x05` = Trigram, `0x06` = DomainSplit, `0x07` = TemporalInterval). |
| `0x000B` | `Reserved1` | `uint8_t` | 1 Byte | `0x00` alignment padding. |
| `0x000C` – `0x000F` | `NameOffset` | `uint32_t` | 4 Bytes | 0-indexed byte offset into String Table (e.g., `"idx_user_email\0"`). |
| `0x0010` – `0x0017` | `DataOffset` | `uint64_t` | 8 Bytes | Absolute 128B-aligned file offset to index data payload blob. |
| `0x0018` – `0x001F` | `DataBytes` | `uint64_t` | 8 Bytes | Total byte size of index data payload blob. |
| `0x0020` – `0x0027` | `PayloadFeatureMask` | `uint64_t` | 8 Bytes | Generic Index Feature Bitmask (e.g. hash seed, metric flags). |
| `0x0028` – `0x003F` | `ReservedPadding` | `uint8_t[24]` | 24 Bytes | Reserved for future index engine parameters (`0x00`). |

---

### 4.4 Optional Snapshot Topology & Topology Inspection Opcodes (`0x19` .. `0x1C`)

In accordance with the Impulse Graph Engine physical snapshot format specification, **all structural topology representations (CSR, CSC, COO) and Key Catalogs are fully optional**:
* **CSR (Forward Out-Edges $u \to v$)**: Optional. Opcodes `OP_CSR_*` fail-fast with `IMPULSE_VM_ERR_NULL_SNAPSHOT` if absent.
* **CSC (Reverse In-Edges $v \leftarrow u$)**: Optional. Opcodes `OP_CSC_*` fail-fast with `IMPULSE_VM_ERR_NULL_SNAPSHOT` if absent.
* **COO (Coordinate Edge List $[E, 2]$)**: Optional. Opcodes `OP_COO_*` fail-fast with `IMPULSE_VM_ERR_NULL_SNAPSHOT` if absent.
* **Key Catalogs (Dense Node ID $\leftrightarrow$ String Key / UUID)**: Optional. Opcodes `OP_MAP_KEYS_TO_DENSE` fail-fast if absent.

To enable dynamic adaptive query execution without runtime exception traps, `ImpulseVM` provides 4 dedicated **Topology Inspection Opcodes**:

| Opcode ID | Instruction Signature | Description | Result & Flags |
| :--- | :--- | :--- | :--- |
| **`0x19`** | **`OP_HAS_CSR R_DST, REL_ID`** | Inspects if relation `REL_ID` has CSR forward offsets installed | `R_DST = 1` if present, `0` if absent.<br>Sets `ZF = 0` (present) or `ZF = 1` (absent). |
| **`0x1A`** | **`OP_HAS_CSC R_DST, REL_ID`** | Inspects if relation `REL_ID` has CSC reverse offsets installed | `R_DST = 1` if present, `0` if absent.<br>Sets `ZF = 0` (present) or `ZF = 1` (absent). |
| **`0x1B`** | **`OP_HAS_COO R_DST, REL_ID`** | Inspects if relation `REL_ID` has COO edge list installed | `R_DST = 1` if present, `0` if absent.<br>Sets `ZF = 0` (present) or `ZF = 1` (absent). |
| **`0x1C`** | **`OP_HAS_KEY_CATALOG R_DST, DOMAIN_ID`** | Inspects if domain `DOMAIN_ID` has String/UUID key catalog installed | `R_DST = 1` if present, `0` if absent.<br>Sets `ZF = 0` (present) or `ZF = 1` (absent). |
| **`0x1D`** | **`OP_DENSE_WALK R_DST, R_SRC, REL_ID`** | Dense bitmask grid matrix traversal | Traverses `ENCODING_DENSE` bitmask grid relation. |
| **`0x1E`** | **`OP_CREATE_SCRATCH_INDEX DOMAIN, ATTR, TYPE`** | Idempotently creates secondary index in transient scratch memory | Builds scratch index in RAM / `.imps.idx` sidecar if absent. |
| **`0x1F`** | **`OP_DROP_SCRATCH_INDEX DOMAIN, ATTR, TYPE`** | Idempotently drops secondary index from transient scratch memory | Frees transient scratch index. |
| **`0x20`** | **`OP_HAS_DENSE R_DST, REL_ID`** | Inspects if relation `REL_ID` is encoded as a `ENCODING_DENSE` bitmask grid | `R_DST = 1` if present, `0` if absent.<br>Sets `ZF = 0` (present) or `ZF = 1` (absent). |

---

### 4.3 Detailed Physical Storage Rules for Attributes

Attribute storage layout depends on whether the attribute is fixed-width (scalar / vector) or variable-length.

#### 1. Fixed-Width Primitives & Vector Attributes ($D \ge 1$)
* **Location**: Edge attributes sit in the **Relation Block** immediately following topology arrays; Node attributes sit in **Node Domain Blocks**.
* **Offset & Alignment**: Data array begins at absolute file offset `DataOffset`, aligned to a 128-byte boundary.
* **Element Indexing**: Element $i$ ($0 \le i < K$, where $K = E$ for edges or $K = N$ for nodes) starts at byte offset:
  $$\text{ByteOffset}(i) = \text{DataOffset} + (i \times D \times \text{sizeof(BaseType)})$$

#### 2. Variable-Length String & Binary Attributes (`VAR_STRING` 0x0B, `VAR_BYTES` 0x0C)
* **Offsets Array**: Stored at 128B-aligned `OffsetsOffset` containing an array of $K + 1$ 32-bit unsigned integers (`uint32_t offsets[K + 1]`), where `offsets[0] = 0`.
* **Data Payload Blob**: Stored at 128B-aligned `DataOffset` containing the raw concatenated UTF-8 text or binary bytes.
* **Slice Extraction**: Payload bytes for element $i$ are extracted from `DataOffset + offsets[i]` with byte length `offsets[i + 1] - offsets[i]`.
---

## 5. Section 4: Key Catalogs & ID Mappings

Section 4 stores the off-heap index structures required to resolve external business keys (Strings, UUIDs, Integers) to internal dense `0` to `N-1` Node IDs, and vice-versa. 

In accordance with the physical specification, $O(N)$ linear scans or heap allocations for key resolution are prohibited. All mappings MUST be performed in $O(1)$ or $O(\log N)$ using 128-byte aligned zero-copy memory mapped structures.

### 5.1 Dense ID to Key Resolution ($O(1)$ Array Lookup via `KeyAttrIndex`)
The forward mapping (Dense ID $\to$ External Key) is implemented natively by storing the external keys as a standard **Node Domain Attribute** referenced explicitly by `DomainCatalogEntry.KeyAttrIndex` (`0`..`AttrCount - 1`, or `0xFFFF` if no external key column is present and dense ID is the identity key):
- For fixed-width keys (e.g. `INT64`), the dense ID directly indexes the 128B-aligned `data_ptr` array of `DomainAttributes[KeyAttrIndex]` ($O(1)$ lookup).
- For variable-length keys (e.g. `VAR_STRING`, `UUID128`), the dense ID indexes the `offsets_ptr` array of `DomainAttributes[KeyAttrIndex]` to locate the slice within its `data_ptr` blob ($O(1)$ lookup).

### 5.2 Key to Dense ID Resolution ($O(1) / O(\log N)$ Reverse Index)
The reverse mapping (External Key $\to$ Dense ID) requires a **Secondary Index Directory Entry** targeting the Node Domain (`RelationID = 0xFFFF`, `AttributeIndex = DomainCatalogEntry.KeyAttrIndex`). 

The structural format of the Section 4 index block depends on the `key_type` defined in the Domain Catalog:

* **Variable Length Strings & UUIDs (`VAR_STRING`, `UUID128`)**:
  - Requires **IndexType `0x04` (IMP_INDEX_MINIMAL_PERFECT_HASH)**. 
  - Resolves string keys to dense IDs in $O(1)$ time with $\approx 2-3$ bits/key overhead.
* **Fixed-Width Integers (`INT32`, `INT64`)**:
  - Requires **IndexType `0x01` (IMP_INDEX_PERMUTATION)** or a direct sorted array.
  - Resolves integer keys to dense IDs in $O(\log N)$ time via binary search.

---

## 6. Footer Block & S3 Streaming Upload Specification

### 6.1 Single-Pass S3 Ingestion
For unseekable S3 multi-part uploads, signatures, SHA-256 digests, and catalog directories are serialized into the **Footer Block at EOF**.

### 6.2 16-Byte Footer Trailer Specification
Every compliant v0.10.0+ snapshot MUST terminate with exactly 16 bytes at EOF:

```c
typedef struct impulse_footer_trailer {
    uint64_t footer_length;    // 8 Bytes: Byte size of Footer Block (including this 16-byte trailer)
    uint32_t spec_version;     // 4 Bytes: Protocol version (0x000A / 0x000B)
    uint32_t footer_magic;     // 4 Bytes: "IMPS" (0x494D5053)
} impulse_footer_trailer_t;     // Exactly 16 Bytes at EOF
```

### 6.3 Footer Metadata & Payload SHA-256 Verification Contract
The Footer Block starts at `footer_start = file_size - footer_length` and begins with the little-endian metadata stream (`uint32_t entry_count`, followed by `entry_count` entries of `uint16_t key_len`, UTF-8 key bytes, `uint32_t val_len`, value bytes):
1. **Canonical Digest Storage**: Writers emitting payload integrity digests MUST compute SHA-256 over the exact byte range `[0, footer_start)` (Page 0 + all data sections prior to the Footer Block) and store the 64-byte lowercase hexadecimal digest under metadata key `"impulse.sha256"`. (Legacy streaming writers may additionally append the raw 32-byte digest immediately following the metadata KV stream prior to any 128-byte padding and the 16-byte trailer.)
2. **Mandatory Fail-Fast Reader Verification**: When a reader opens a snapshot with checksum verification enabled (`verifyChecksum = true`), it MUST locate `"impulse.sha256"` (or, for legacy compatibility, a non-zero 32-byte binary digest immediately following the metadata KV stream), hash `[0, footer_start)`, and reject the snapshot on digest mismatch. If **no digest is present** while `verifyChecksum = true`, the reader MUST fail fast — silently returning success is prohibited.
3. **Section Bounds & Raw Encodings**: Every non-empty section offset MUST satisfy `offset >= 4096` (never aliasing Page 0) and `(offset & 127) == 0`. Uncompressed raw topology encodings `0x00` (`RAW_UINT32`), `0x02` (`RAW_UINT16`), `0x06` (`FLAT_FORWARD`), and `0x07` (`RAW_UINT64`) are all valid per `v0.11.0.yaml`, and `section_features` bits MUST conform strictly to `IMPULSE_SECTION_FEAT_*` (`bit 0 = RAW_UINT32`, `bit 2 = RAW_UINT16` on v0.9 / `VIRTUAL_RELATION` only on v0.10+).
4. **Relation Topology Structural Invariant Bits (`v0.11.0+`)**: Relation descriptors MAY set structural guarantee bits in `section_features` to enable zero-copy direct-CSR execution in `OP_GRAPH_KERNEL` without scratch adjacency materialization:
   - `IMPULSE_SECTION_FEAT_CSR_SORTED` (`0x0800`, bit 11): Neighbor lists in every CSR row are strictly ascending (`col[j] < col[j+1]`, implying no parallel duplicate edges).
   - `IMPULSE_SECTION_FEAT_NO_SELF_LOOPS` (`0x1000`, bit 12): No edge satisfies `u == v`.
   - `IMPULSE_SECTION_FEAT_SYMMETRIC` (`0x2000`, bit 13): Every directed edge `(u, v)` has a reciprocal edge `(v, u)`.
   - `IMPULSE_SECTION_FEAT_SIMPLE_UNDIRECTED` (`0x3800`): Convenience mask (`CSR_SORTED | NO_SELF_LOOPS | SYMMETRIC`).
   - `SnapshotWriter` automatically verifies and sets `CSR_SORTED` and `NO_SELF_LOOPS` during single-pass write when the input CSR satisfies those invariants.

---

## 7. Hardware Alignment & C-ABI Macros

```c
// 128-Byte Alignment for AVX-512 SIMD & GPU Warp Coalescing
#define IMPULSE_ALIGN_128(offset) (((offset) + 127ULL) & ~127ULL)

// 4KB Page Alignment for OS Virtual Memory Area (VMA) Isolation
#define IMPULSE_ALIGN_4K(offset)  (((offset) + 4095ULL) & ~4095ULL)
```

---

## 8. Future Research & Architectural Explorations

### 8.1 Multi-Snapshot Query Execution & Cross-Snapshot Relation Namespacing

Future specification iterations explore allowing single queries (`ImpulseVM` execution pipelines) to bind and traverse across multiple `.imps` binary snapshots (e.g., Snapshot `A` containing relations `rel0..10`, and Snapshot `B` containing relations `rel11..13`).

#### Core Design & Research Directives:

1. **Relation Namespacing & Virtual Directory Table**:
   - **Syntax & Disambiguation**: Enforce namespace resolution (`SnapshotAlias::RelationName`, e.g., `A::userToGroup`) to prevent relation collisions across snapshots.
   - **Composite Relation Handles**: Expand 16-bit relation handles in `impOps` to 32-bit composite handles `(SnapshotID << 16) | LocalRelID` or construct a thread-safe `VirtualRelationDirectory` at query compilation time.

2. **Node ID Space Alignment & Key Compatibility**:
   - **Identity Verification**: Enforce snapshot bind-time verification comparing node domain names, entity counts, primary key schemas, and domain identity hashes.
   - **Zero-Copy Pass-Through**: For snapshots generated against identical baseline node ID catalogs (e.g., base snapshot + delta snapshots), preserve sub-microsecond direct $O(1)$ node indexing.
   - **Dense Translation Vectors (`OP_REMAP_ID_SPACE`)**: For mismatched node ID orderings across snapshots, construct or mmap dense remapping vectors (`map_A_to_B[node_id_A] -> node_id_B`) to translate frontier node bitsets between snapshot steps without allocation overhead.
   - **Bounds Safety**: Enforce domain count bounds checking ($N_A$ vs $N_B$) to prevent out-of-bounds memory access during CSR row offset lookups.

3. **Off-Heap String Table & Attribute Memory Isolation**:
   - **String Pool Base Pointer Isolation**: Scope variable-length UTF-8 string offsets (`VAR_STRING`) to their originating snapshot's string pool pointer (`string_table_base_A` vs `string_table_base_B`) to avoid cross-snapshot memory corruption in attribute filter opcodes (`OP_FILTER_ATTR_STR`).
   - **Attribute Schema Unification**: Standardize bitwise primitive types across snapshots to ensure vector operations (`OP_MXV`) run without runtime alignment or type-coercion overhead.

### 8.2 ImpulseVM Register Windowing & 64 KB Off-Heap Scratch Baseline

`ImpulseVM` query execution contexts (`VmQueryContext` / `impulse_vm_context_t`) establish a **64 KB (`65,536` bytes)** default baseline off-heap scratch memory allocation.

#### Specification Constraints & Directives:
1. **64 KB Default Off-Heap Scratch Baseline**:
   - Every `VmQueryContext` instance pre-allocates 64 KB of 64-byte aligned off-heap scratch memory upon initialization.
   - 64 KB is guaranteed to fit 100% inside CPU **L2 Data Cache** (~512 KB to 1 MB per core on x86-64 and ARM64 processors), eliminating DRAM latency during query execution.
2. **Register Windowing Stride**:
   - Subroutine calls (`OP_CALL`) shift register windows forward (increasing memory offsets) by a stride of 12 registers (96 bytes per frame step).
   - The 64 KB default scratch allocation supports up to **680 recursive call steps** out of the box with **zero off-heap dynamic memory allocations** during query execution.
3. **Upfront Capacity Assertion (`.scratch_bytes`)**:
   - Queries requiring deeper recursion (e.g. 10,000-step Depth-First Search or complex recursive graph traversals) declare their required capacity upfront in assembly headers via `.scratch_bytes 1048576` (1 MB) or using `OP_ALLOC_SCRATCH R_DST, BYTES` (`0x73`).

4. **Multi-Snapshot Lifecycle & Execution Safety**:
   - **Atomic Ref-Counting & Thread Safety**: Extend `VmQueryContext` to maintain atomic read-locks and reference counts across all participant snapshot `mmap` handles to prevent OS page faults (`SIGBUS`) during dynamic snapshot unmapping or hot-swapping.

### 8.2 Dynamic Delta Overlay for In-Memory Graph CRUD Operations (v0.9.2+ Feature Roadmap)

A major future research initiative slated for the **v0.9.2+ feature roadmap** focuses on evaluating dynamic in-memory **Delta Overlays** (`CsrDeltaLayer`) for handling real-time Graph CRUD operations (insertions/deletions of nodes and edges, and node/edge attribute mutations) directly on top of immutable `.imps` zero-copy snapshots.


#### Architectural Challenges & Empirical Verification Mandate:

1. **Traversal Performance Overhead Hypothesis**:
   - **Tombstone Bitset Evaluation**: Marking deleted nodes/edges via `RoaringBitmap` or dense bitset tombstones requires per-neighbor bitwise checking during `OP_CSR_WALK`, potentially disrupting AVX-512 SIMD vector loops.
   - **Dual-Path Adjacency Merging**: Traversing inserted edges requires merging static contiguous CSR array reads with dynamic in-memory adjacency lists, introducing pointer indirection, cache line misses, and branch mispredictions.
   - **Attribute Mutation Overlays**: Overriding fixed-width SoA attribute arrays or variable-length string blobs with dynamic Copy-on-Write (CoW) maps breaks contiguous off-heap array alignment.

2. **Empirical Benchmark Verification Requirement**:
   - In accordance with empirical verification standards, the engine design team hypothesizes that dynamic delta overlays will incur a measurable performance penalty compared to raw zero-copy `mmap` snapshots.
   - Rigorous empirical micro- and macro-benchmarks (measuring MTEPS throughput, QPS, L1/L3 cache misses, and branch misprediction rates via JMH and Google Benchmark) must be conducted to establish exact performance curves across varying delta scale ratios (0.1% to 10% mutation volume).

3. **Trade-Off Analysis & Valid Workload Scenarios**:
   - **Real-Time Read-After-Write (RAW) Consistency**: For Relationship-Based Access Control (ReBAC / Zanzibar), fraud detection, and transactional security, paying a modest traversal latency penalty ($0.2\mu\text{s} \to 1.5\mu\text{s}$) to guarantee instant sub-millisecond Read-After-Write freshness is a highly valid trade-off compared to serving stale access control reads while awaiting offline snapshot compaction.
   - **High Read-to-Write Ratios ($>99\%$ Read, $<1\%$ Mutation)**: For workloads where $99.9\%$ of edges are read zero-copy from disk `mmap` and only $0.1\%$ hit the delta layer, overall query latency degrades by only 5%–15%, avoiding the massive CPU and disk I/O cost of rebuilding multi-hundred-gigabyte snapshots for single mutations.
   - **Resource-Constrained Environments**: For edge nodes or cloud instances with strict I/O caps, delta overlays bound write amplification to $O(\Delta)$ memory footprint rather than $O(\text{Snapshot Size})$ disk writes.

4. **v1.0 Tolerable Overhead Guidance & Benchmark SLA ($\le 20\%$ Latency Degrade Target)**:
   - **v1.0 Performance SLA Standard**: A **$\le 20\%$ max latency overhead** ($\text{Latency}_{\text{delta}} \le 1.20 \times \text{Latency}_{\text{snapshot}}$ for low mutation volumes $\Delta \le 1\%$) is formally established as the target performance budget for v1.0 releases.
   - **Compaction Trigger Signal**: If empirical benchmark execution demonstrates traversal overhead exceeding 20%, `impulse-engine` runtime automatically triggers background **A/B Snapshot Compaction** to re-baseline the delta layer into a new `.imps` snapshot and restore sub-microsecond zero-copy speeds.
   - **SIMD Masking Mandate**: To satisfy the $\le 20\%$ target budget, tombstone bitset evaluation inside `impOps` must use vector bitwise masking (e.g. AVX-512 `vpandn` or Java Vector API bitwise masks) rather than scalar `if (isDeleted)` branches.




