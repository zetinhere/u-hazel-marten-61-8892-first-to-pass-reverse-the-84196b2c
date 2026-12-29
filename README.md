# Last Line First, Byte for Byte

![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-reverse-the-84196b2c.svg)
![rank](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-reverse-the-84196b2c/zetinhere/u-hazel-marten-61-8892-first-to-pass-reverse-the-84196b2c/rank.svg)
![reward](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-reverse-the-84196b2c/zetinhere/u-hazel-marten-61-8892-first-to-pass-reverse-the-84196b2c/reward.svg)

Entry for the make.fun bounty
[First to pass: reverse the lines of a file](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-reverse-the-84196b2c).

`main.ts` writes the input file's lines in reverse order, each line
keeping exactly its bytes:

- Only LF (U+000A) ends a line. A carriage return before it, a
  vertical tab, form feed, U+0085, U+2028, U+2029, a BOM anywhere,
  NULs, blanks at either end and every other character belong to
  their line and come back where they were.
- A trailing LF ends the last line and no empty line follows it; a
  last line with no LF is a line all the same and gains one in the
  answer. An empty file gives an empty answer, still written.

Byte 0A never occurs inside a multi-byte UTF-8 sequence, so the
program never decodes the text at all: it records where each line
starts in the raw bytes, then copies the lines into one pre-sized
output buffer in reverse order, each followed by LF. No decoder to
drop a leading BOM, no string split to invent a phantom final line,
no per-line allocation and no quadratic front-insertion, so the
largest allowed files (10,000,000 bytes, 1,000,000 lines, a
2,000,000-byte line) run in a small fraction of a second.

Run as `node main.ts`; it reads the single `.in` file from
`MAKEFUN_INPUT_DIR` (default `/input`) and writes the matching `.out`
file to `MAKEFUN_OUTPUT_DIR` (default `/output`).

## License

MIT — see [LICENSE](LICENSE).
