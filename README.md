# VOD Downloader

A small Go service that saves an HLS video stream (an `.m3u8` playlist) to disk as segment files, so it can be watched offline or processed later. I built it to learn how HLS works: master and media playlists, picking a variant, and pulling segments down reliably.

It's meant for streams you have the right to save, such as your own content or a test stream.

## How it works

- You send it a name, an episode and the playlist URL.
- It reads the master playlist, picks a variant, then downloads every segment of the media playlist.
- Each segment is written to a temporary file first and renamed when it's complete, so a cut connection never leaves a half-written file behind.
- Files land in `VOD_DIR/<name>/<episode>/`.

## Run it

```bash
make run          # or: go run ./cmd
```

Settings live in `.env` (`PORT`, `VOD_DIR`). Then:

```bash
curl -X GET localhost:8080/api/Media/Ingest/VOD \
  -d '{"name":"demo","episode":"1","url":"https://example.com/stream/master.m3u8"}'
```

## Status

Early and personal. It works for simple streams, but it's local-only on purpose: there's no auth, no URL allowlist and no retry limit yet, so don't expose it to a network.

Built with Go and [chi](https://github.com/go-chi/chi).
