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