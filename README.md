# csv

CSV parse and stringify.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install csv
htpl pm install csv@0.1.1
```

## Usage

```html
<import src="gadgets/csv/gadget.htpl" />
```

## API

- `parse_rows(text: string) -> array`
- `parse(text: string) -> array`
- `stringify(rows: array) -> string`
- `stringify_objects(objs: array, headers: array) -> string`
- `json_escape(s: string) -> string`

## Notes from the source

csv gadget 0.1.1 - CSV parse and stringify, pure HTPL.
      Public API:
        parse_rows(text: string) -> array
          Parse CSV text into an array of rows; each row is an array of
          strings. Character-by-character state machine: a field that
          starts with '"' is quoted and may contain commas, newlines and
          '""' escapes (a doubled quote inside a quoted field is one
          literal quote); a quote in the middle of an unquoted field is
          literal. '\r' is stripped, so '\r\n' and '\n' both end a row.
          A trailing newline does not produce an extra row; an empty
          string parses to []. An unterminated quoted field is read
          leniently (its content is kept, no error).
        parse(text: string) -> array
          Like parse_rows, but the first row is headers and each later
          row becomes an object mapping header -> value. A row shorter
          than the headers gets null for the missing values; extra
          values are ignored. Empty text, or headers only, gives [].
          All values are strings (CSV has no other types).
        stringify(rows: array) -> string
          Rows (arrays) back to CSV text, one row per line, with a
          trailing newline when there is at least one row ('' for no
          rows). A field is quoted when it contains a comma, a quote, a
          newline or a carriage return; quotes inside are doubled. Null
          fields become empty; other non-string values are stringified
          with str().
        stringify_objects(objs: array, headers: array) -> string
          Objects to CSV text: the header row first, then one row per
          object in headers order. A missing key becomes an empty field.
          Behaviour fix 2026-11-23 (Phase 20): the row-building loop
          used to call obj_row(objs[i], headers), which moved
          `headers` on the first row and failed for 2+ rows ("use of
          moved value 'headers'"); the loop is now inlined here so
          headers is only read by index and obj_row is kept as a
          single-row helper. Version stays 0.1.1.
        json_escape(s: string) -> string
          Escape a string for inclusion inside double quotes in JSON:
          backslash, quote, newline, carriage return, tab.
      Round trip: parse(stringify(rows)) == rows, and
      parse(stringify_objects(objs, headers)) gives back the objects
      (as string values, missing keys as '').

## License

MITNC-1.0. See [LICENSE](LICENSE).
