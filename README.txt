CSV parser test pack

Each numbered file targets a behavior of the supplied CsvParser.

Expected outcomes (based on the code provided):
- 01-10: should parse successfully (10 includes an empty avatar, which is accepted).
- 11: returns an empty list.
- 12: returns an empty list.
- 13-15: throws MISSING_REQUIRED_COLUMNS.
- 16: throws MISSING_COLUMN_VALUE (avatar).
- 17-19: throws INVALID_ISSUE_COUNT.
- 20-23: invalid date rows are silently skipped; parse returns an empty list for these single-row files.
- 24-25: throws UNEXPECTED_QUOTE.
- 26 and 28: throws UNEXPECTED_CHARACTER.
- 27: throws UNCLOSED_QUOTE.
- 29: the blank line becomes a one-column row and should throw MISSING_COLUMN_VALUE (surname).
- 30: keeps the two valid rows and silently skips the invalid issue-count/date rows.
- 31: duplicate header behavior: toMap() keeps the last firstname index, so the first data row is likely to fail with MISSING_COLUMN_VALUE (the sixth column is absent).
- 32: throws MISSING_REQUIRED_COLUMNS (avatar).

Important notes:
1. Your parser does not currently reject empty names, empty avatar, negative issue counts, duplicate headers, or extra columns by explicit validation.
2. Invalid dates and other non-CsvParsingException row errors are caught and skipped, not rethrown.
3. A timestamp like 1995-04-12T10:30:00Z works because only the first 10 characters are parsed.
4. Empty file and header-only file both return an empty list.
5. The parser does not accept whitespace between a closing quote and the next comma/newline; file 28 intentionally tests this.
