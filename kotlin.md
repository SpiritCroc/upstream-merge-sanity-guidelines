# Kotlin-specific guidelines

See also `common.md` for common guidelines.

- Extensions functions are your friend. Much code can be easily avoided to be put into upstream code by just defining extension functions on some suitable function you need to operate on.
- When writing new code related to just one file, say `TimelineView.kt`, name your new file based on the original file with `Sc` prefix and `Extensions` suffix, e.g. `ScTimelineViewExtensions.kt`. Put it in the same package to avoid having to add import statements.
- If you want to conditionally overwrite a non-nullable value, you can do some function in a separate file which does `if (condition) downstreamValue else null`, and then do a oneline patch in the upstream file, e.g. `val barColor = scBarColor() ?: ElementTheme.barColor`
- Don't add `// SC` comments to imports, just put the imports where they would naturally be.
