# subtitle-shift

Moves subtitle timings by a fixed offset and keeps the file valid. Made for the usual case: audio starts 2.3 seconds late after a re-encode.

## Usage

```
subtitle-shift movie.srt --by 2.3
subtitle-shift movie.ass --by -1.5 --out fixed.ass
subtitle-shift subs/ --by 2.3 --in-place
```

## Supported

- SRT: `00:00:01,000 --> 00:00:04,000`
- ASS/SSA: `Dialogue: 0,0:00:01.00,...` plus the `[Script Info]` timing fields

## Checks

- Negative timestamps are clamped at zero and reported.
- Overlapping cues after the shift are listed, not silently merged.
- `--verify` prints the first and last cue before and after.

## Notes

UTF-8 and UTF-8 with BOM are preserved; other encodings must be converted first.

## License

MIT
