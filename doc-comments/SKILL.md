---
name: doc-comments
description: House style for Rust doc comments (///) and code comments in this project. Load this BEFORE making or planning ANY change to this codebase, not only when a comment is the explicit goal. Almost every edit, feature, bug fix, or refactor ends up touching a /// doc comment or // code comment somewhere, so treat this as a standing prerequisite for code work, not something to fetch only once you're mid-comment. Load it at the start, including in plan mode or when drafting an implementation plan, before writing the first line of code or plan text. Also use when reviewing existing comments for style.
---

# Doc comment style

This skill captures the user's preferences for doc comments and code comments in this
codebase. It is a living document. When the user gives feedback on a specific comment,
generalize the feedback into a rule below rather than only fixing the one instance. Do not
add worked examples to this file; keep it instructions-only.

## Grammar and mechanics

- Write full sentences: capitalize the first word, end with a period.
- Never use em dashes. Break the sentence into two, or use a comma, instead.
- Use minimal text to convey the purpose of the code. Minimal does not mean incomplete: don't
  cut information the reader actually needs, such as invariants, preconditions, units, or
  ownership requirements, for the sake of brevity.
- Avoid parentheticals. If a parenthetical would carry real content, such as a caveat, a
  condition, or an aside, rewrite it as its own sentence or fold it into the main sentence with
  a comma instead of nesting it in parens. Reserve actual parens for short, incidental asides
  like a unit or an abbreviation, not for clauses that carry the sentence's main point.

## Content and tone

- State the invariant, precondition, or behavior directly rather than narrating the reasoning
  behind it or describing how some other function enforces it.
- Don't explain when or why to prefer a different function unless that guidance is the whole
  point of the comment. A short pointer to the alternative, such as a doc link, is enough;
  don't re-derive the caller's decision process in prose.
- Don't restate what's already conveyed by the signature, types, or a doc link target. Say the
  thing that isn't otherwise obvious.
- Describe the function's contract, meaning what it returns, what it requires, and what it
  means, rather than how it's implemented internally. Only mention the implementation approach
  when it's something the caller genuinely needs to choose the right function, such as its
  complexity, blocking behavior, or a cost/guarantee tradeoff against an alternative. Skip it
  for something like a constant-time lookup, where the caller never needs to reason about the
  mechanism to use it correctly.

## Revising comments after a correction

- When a comment is rewritten because the design changed, such as the user saying the code
  shouldn't work the old way but a new one, or a type's scope or ownership shrinking, write the
  new comment as if describing the code fresh. State what it is now, not what it isn't, and
  don't contrast it with the earlier, now-wrong version, such as "this doesn't hold X" or
  "unlike before, this no longer does Y".
- A reader encountering the code for the first time never saw the earlier version, so a comment
  that exists only to rule it out gives them no information. Only mention a rejected
  alternative if it's a real, currently-live design decision the reader needs to know, such as
  "this holds a copy rather than a reference because X," not a leftover from how the code used
  to work.

## Rustdoc references

- Reference in-scope types and items with intra-doc link syntax: `` [`SomeType`] ``,
  `` [`some_fn`] ``.
- If the referenced item is not already in scope at that point in the file, add a
  reference-style link definition at the bottom of the doc comment using proper rustdoc
  syntax, such as `` [`SomeType`]: crate::module::SomeType ``.
- Link the item that's actually relevant to the point being made, such as a type, a specific
  method, or a module, rather than defaulting to the broadest or nearest available target.

## Scope of cross-file references

- Prefer intra-doc links (`` [`Type`] ``) over raw file paths written as prose, such as
  `crates/server/src/frames/building.rs`. A raw path goes stale silently on rename or move and
  creates coupling that isn't enforced by anything.
- Keep references to other files, modules, or crates scoped to what this specific piece of code
  actually needs the reader to know, not general "see also, related code lives here" pointers.
  Every reference is something a future rename has to remember to fix, so each one should earn
  its keep.
- This doesn't mean never reference other files. When a real dependency or invariant spans
  files, such as this code assuming another system has already run or a constant needing to
  match one defined elsewhere, say so and point at it. Don't reach for a distant file just to
  give extra background the reader doesn't need for this code to be correct.
