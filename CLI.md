As we work on the core, it is important to test core features such as playing and rendering project files.

```bash
./rmms render flac ./
```

## Playing Projects
Playing is similar to rendering a project, but it will automatically connect to an output device.

idea: display progress

## Streaming to sdout
Most of the commands should have a ``--sdout`` flag. In doing so, the output will be displayed to standard output (the terminal).

idea:
```bash
./rmms render music.rmmp \
  --format=pcm \
  --rate=44100 \
  --channels=2 \
  --sdout | someprogram
```

Idea: If we need extra data, we could contain the raw audio in packets:
```json
{
  "track": null,
  "chunk": ["base64 data"],
  "errors": null,
  "ticks": 2345,
  "progress": 14.88,
}
```

## Converting Project Files

## Dumping samples from Project files