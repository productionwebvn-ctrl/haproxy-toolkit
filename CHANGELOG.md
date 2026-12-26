# Changelog

## 1.2.0 (2026-12-26, uploaded; JetBrains review takes up to 2 business days)
- Keyword data refreshed from the final HAProxy 3.5 manual: 2 new proxy keywords, 6 global keywords, 5 sample fetches and 3 converters; the first release of each keyword is now derived from the manuals of 2.4, 2.6, 2.8, 3.0, 3.1, 3.2, 3.3, 3.4 and 3.5.
- Target version check: 3.5, 3.3 and 3.1 can now be chosen in Settings | Languages & Frameworks | HAProxy.
- Quick documentation links to the HAProxy 3.5 manual.
- Error reporting: "Report to HAProxy Toolkit (GitHub)" in the IDE's error dialog opens a pre-filled issue with the plugin version, IDE build and stack trace. The plugin itself sends nothing.
- User guide and links to the documentation and the issue tracker.
- Compatibility verified on IntelliJ IDEA 2024.3 and 2026.3 with no deprecated or internal API usages.

## 1.1.0 (2026-11-09)
- New name: HAProxy Toolkit.
- New inspections: rule order, timeouts without a unit, HTTP rules in a TCP proxy, unused backends, target HAProxy version.
- Quick-fixes: create the missing backend, declare an ACL, add missing timeouts, remove an unused ACL, add a time unit.
- Sample fetches and converters: completion, highlighting and documentation, also inside `%[...]`.
- Reformat Code, live templates, gutter icons from a backend to the rules that use it.

## 1.0.0 (2026-11-09)
- First release: highlighting, completion, navigation, rename, quick documentation, structure view, folding and nine inspections.
