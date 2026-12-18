# ADR-0004 — Memory-Mapped Source & Structural Tape

Project: HAL-Storm-OCaml

## Context

The streaming parser builds a Structural Tape containing structural entries, absolute source offsets, lengths and links. Once the Tape is built, navigation does not require parsing the document again. Key comparison and value extraction still require access to the original source bytes.

## Decision

Use a read-only memory mapping (`mmap`) as the source for random access to an unchanged file while querying its Structural Tape.

- Keep the Structural Tape in process memory.
- Map the source file into the process virtual address space.
- Read source ranges using their offset and length.
- Let the operating system manage physical pages.
- Implement the mapping with OCaml's `Unix.map_file`, `Bigarray` and `Cstruct.of_bigarray`.

Keep streaming Tape construction as a separate operation. Compatibility between a mapped source and the mutating Markov algorithm is outside this decision and requires separate consideration. Existing Tape representation and structural navigation remain unchanged.

## Rationale

The computation operates on structural indices and logical source offsets independently of how the operating system places file pages in physical memory. Mapping allows range access without first copying the whole file into an OCaml byte buffer. It does not remove physical I/O costs; those are managed by the operating system and must be measured.

## Consequences

### First experiment

Using the USDA Foundation Foods dataset:

1. Build the Structural Tape with the existing streaming parser.
2. Map the source file read-only.
3. Perform one-level and recursive key searches.
4. Extract the corresponding values.
5. Measure search time and memory use with cold and warm file caches.

### Constraints

- Keep the source file unchanged while its Tape and mapping are in use.
- Mapping does not eliminate physical disk I/O.
- Confirm performance benefits by experiment.
- Additional indexes and selective hashing are independent optimizations and are not part of this decision.

## Status

Accepted — 2026-12-18. MirageOS is a separate research direction: investigate whether the computational core can be preserved while comparing memory, I/O and execution under OCaml/Eio/Linux and OCaml/MirageOS. A move to MirageOS is outside the current milestone. Related: Structural Tape Engine & Dynamic Binary RPC; the USDA Foundation Foods experiment.
