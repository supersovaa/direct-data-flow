---
name: direct-data-flow
description: Use when implementing, refactoring, or reviewing code. Examine how data and calls reach their consumers.
---

# Direct Data Flow

When the affected code passes or transforms data, trace the producer-to-consumer path. Include serialization, conversions, intermediate values, forwarding wrappers, and adapters along that path.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| 実装 | データを受け渡すコードを実装・改修する |
| テスト・検証 | データを受け渡すテストコードを実装する |
| レビュー | コードの変更をレビューする |

## Core rule

Trace the complete data path from producer to consumer and prefer the most direct path that preserves required meaning, contracts, and behavior.

## Evaluate the path

1. Identify the source data, the destination's required representation, and the contracts of genuine boundaries.
2. Trace the affected calls and representations, including conversions, encode/decode stages, temporary values, allocations, copies, forwarding wrappers, and adapters.
3. Compare the whole path with the most direct alternative supported by the existing types, interfaces, and library APIs.
4. Keep stages that perform independently required work, such as validation, normalization, semantic transformation, format compatibility, ownership or lifetime handling, or adapting a real boundary.
5. Prefer direct serialization, conversion, and calls to the responsible implementation when intermediate steps only forward or re-express the same information.
6. Verify the selected path against actual uses, required formats, failure behavior, and observable contracts. Consider recurring cost where the path is performance-sensitive.

For example, when the destination requires JSON bytes, compare `serde_json::to_string(&value)?.into_bytes()` with `serde_json::to_vec(&value)?`. Use the direct byte serialization when the string has no independent use.

## Responsibility boundaries

This skill owns the directness of data and call paths, including paths built entirely from existing types and APIs.

[`concept-introduction-threshold`](https://github.com/supersovaa/concept-introduction-threshold/blob/main/SKILL.md) owns whether named implementation concepts and abstractions are justified.

[`responsibility-aligned-refactoring`](https://github.com/supersovaa/responsibility-aligned-refactoring/blob/main/SKILL.md) owns coherent operation and state ownership when responsibilities move across implementation boundaries.

Requirements and existing interface contracts determine which representations and conversions are necessary. The surrounding implementation and review workflows own changes, tests, and acceptance.
