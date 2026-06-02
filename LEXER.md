There are fixed number of keywords in Mark Down file. Which are:

### Block-level tokens:
- HEADING        — carries depth (1 through 6)
- PARAGRAPH      — a block of inline content
- CODE_BLOCK     — fenced triple-backtick region
- LIST_ITEM      — a single bullet or numbered entry
- HORIZONTAL_RULE — three or more dashes/asterisks
- BLOCKQUOTE     — lines starting with >

### Inline-level tokens:
- BOLD_OPEN / BOLD_CLOSE
- ITALIC_OPEN / ITALIC_CLOSE
- CODE_INLINE
- LINK_TEXT / LINK_URL
- IMAGE_ALT / IMAGE_URL

### Structural tokens:
- TEXT           — plain characters
- NEWLINE        — line boundary
- BLANK_LINE     — paragraph boundary (two newlines)
- EOF            — end of input


These can easily be map with HTML tags that we are gonna use.

Few examples will be:
```text
### This is a heading line. 
Mapping with HTML
>>> <h3>This is a heading line.</h3>
``` 