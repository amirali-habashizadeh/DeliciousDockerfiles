## 2026-06-22 - [Markdown Rendering in Previews]
**Learning:** When using Python's 'markdown' library to generate previews, a blank line must be inserted between a list item and a nested fenced code block to ensure proper HTML parsing and CSS styling. Without the blank line, the code block may be treated as inline text or incorrectly nested, leading to broken layout in the rendered HTML.
**Action:** Always ensure double-spacing between list items and their nested code blocks in Markdown documentation to maintain consistent rendering across different parsers.
