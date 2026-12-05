# Common guidelines

These guidelines apply to most programming languages.

- Prefer writing new functionality in own downstream files over putting it inline into upstream code. A single function call in upstream code is nicer to merge then big blocks.
- Have a pattern to quickly spot downstream vs upstream code
    - Prefix downstream filenames, e.g. with `Sc` or `sc_` based on language preferences
    - For downstream functions, an `Sc`/`sc_` prefix is appropriate for downstream-specific functionality; generic helpers can use ordinary descriptive names. Identify downstream ownership with either the name prefix or an SC comment—one is required, but do not add both redundantly.
    - SC markers identify downstream-owned code, not merely lines containing downstream changes. Keep unchanged upstream code outside their scope.
    - For entirely new lines, prefer trailing `// SC` when a preceding comment would only increase the diff's line count. For new downstream blocks, put `// SC` on the line before.
    - When a new downstream declaration has a documentation or explanatory comment, put `SC:` into that comment instead of adding a separate marker to the declaration. The marked comment covers the documented declaration as well. For example, use `/// SC: Receive silent notifications…` followed by `AllMessagesSilent,` without a trailing `// SC`.
    - Do not put a bare trailing `// SC` on a partially modified upstream line: that would mark the whole line as downstream. Mark just the downstream part inline, or use a trailing comment explicitly stating exactly what was added, replaced, or removed.
    - For an added operand, place `/* SC */` after its operator, e.g. `if upstream_condition || /* SC */ downstream_condition {`. No end marker is needed when the expression's syntax makes the scope clear.
    - Omit SC comments for obvious mechanical follow-up changes whose downstream origin is clear from immediately adjacent marked code, such as using a newly extracted SC variable in the original expression. Mark meaningful changes to behavior or ownership boundaries; don't annotate every changed line mechanically.
    - When adding multiple functions to upstream files, group them together where possible, and add an `// SC start` in the first line of the block, and an `// SC end` line into the last line. This is only meant for 100% downstream code, don't wrap any upstream code in it. If there's already a bunch of functions group together but each having their own "// SC" comment in the line before its definition, no need to start a new SC block but just follow their example, by adding new functions the same way.
    - If you can already tell from the function name that it's a downstream addition, do not add a SC comment that would be redundant.
- When modifying upstream code, code style is only secondary.
    - Prefer the smallest localized patch. Do not extract, rewrite, delete, or reorganize existing upstream code merely to share logic, reduce duplication, or improve style. Small downstream duplication is preferable to a larger upstream rewrite; only change existing upstream blocks when necessary for the requested behavior.
    - Do not run any auto-formatting on it, keep code style as is.
    - Upstream code commented out with `//` immediately followed by the code (no space) records an intentional downstream override. Preserve those lines verbatim unless the requested change requires touching them.
    - If you need to wrap upstream code in another block level, do not do proper indention, but keep the upstream indention for the block you're wrapping.
      Denote your choice at the start and end in line of the additional braces you added, by commenting with `// SC wrong indention start` and `// SC wrong indention end` to make the intent clear.
    - If you need to disable code that's already in some kind of `if`-block, can just add an `false &&` to the condition.
    - If you want to skip the rest of a functions code conditionally, better to do `if (...) { ... return ` then an if-else, to avoid the `else` block.
    - If you want to skip the rest of a function code unconditionally, can do `if (true) return` instead of commenting it out. The `if (true)` can work around some compilers being unhappy about having unreachable code behind the return.
    - Before finishing, review the diff for marker scope: identify downstream additions and meaningful upstream modifications precisely, without marking unchanged upstream code as downstream or adding redundant markers for obvious mechanical follow-up changes. Check that removed upstream code is necessary for the requested behavior.
