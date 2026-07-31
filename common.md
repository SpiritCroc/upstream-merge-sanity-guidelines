# Common guidelines

These guidelines apply to most programming languages.

- Prefer writing new functionality in own downstream files over putting it inline into upstream code. A single function call in upstream code is nicer to merge then big blocks.
- Have a pattern to quickly spot downstream vs upstream code
    - Prefix downstream filenames, e.g. with `Sc` or `sc_` based on language preferences
    - When adding new blocks to upstream files, add a `// SC` command in the line before
    - When adding multiple functions to upstream files, group them together where possible, and add an `// SC start` in the first line of the block, and an `// SC end` line into the last line. This is only meant for 100% downstream code, don't wrap any upstream code in it. If there's already a bunch of functions group together but each having their own "// SC" comment in the line before its definition, no need to start a new SC block but just follow their example, by adding new functions the same way.
    - If you can already tell from the function name that it's a downstream addition, do not add a SC comment that would be redundant.
- When modifying upstream code, code style is only secondary.
    - Do not run any auto-formatting on it, keep code style as is.
    - If you need to wrap upstream code in another block level, do not do proper indention, but keep the upstream indention for the block you're wrapping.
      Denote your choice at the start and end in line of the additional braces you added, by commenting with `// SC wrong indention start` and `// SC wrong indention end` to make the intent clear.
    - If you need to disable code that's already in some kind of `if`-block, can just add an `false &&` to the condition.
    - If you want to skip the rest of a functions code conditionally, better to do `if (...) { ... return ` then an if-else, to avoid the `else` block.
    - If you want to skip the rest of a function code unconditionally, can do `if (true) return` instead of commenting it out. The `if (true)` can work around some compilers being unhappy about having unreachable code behind the return.
