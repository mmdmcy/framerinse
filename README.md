# FrameRinse

A self-hosted photo server and command-line tool that re-encodes a photo without its metadata, using libvips, and checks the output byte by byte before serving it.

It has no npm dependencies: it uses Node's built-in modules and the libvips command-line tools. It runs over plain HTTP, with no login.


## Layout

- `server.mjs`: The HTTP server, the job store and the upload checks.
- `cli.mjs`: The `framerinse` command: `clean` and `check`.
- `src/pipeline.js`: The clean step: rotate, resize, cover, re-encode.
- `src/vips.js`: The calls to `vips` and `vipsheader`.
- `src/verify.js`: The byte-by-byte check of JPEG, PNG and WebP files.
- `src/metadata.js`: Reads what a file carries besides its pixels.
- `src/decoy.js`: The optional decoy EXIF block for JPEG output.
- `src/app.js`, `index.html`, `styles.css`: The web page.
- `test/`: The tests, run by `npm test`.
- `docs/`: [Architecture](docs/architecture.md) and [product vision](docs/product-vision.md).


## Status

| Check                                 | Linux | macOS | Windows |
|---------------------------------------|-------|-------|---------|
| `npm run check` (50 tests)            | Y     | N     | N       |
| `node cli.mjs --help`                 | Y     | N     | N       |
| The web page on a phone, by hand      | N     | N     | N       |
| HEIC input, on a real photo           | N     | N     | N       |

N: not run there. `npm run check` runs the syntax checks and `node --test`; all 50 tests pass on Linux with Node 24 and libvips installed from the distribution package. The phone and HEIC checks were not run.


## Run

Requires Node.js 24.15 or newer, and the libvips command-line tools `vips` and `vipsheader`. HEIC input needs libvips built with HEIF support.

```sh
sudo apt install libvips-tools   # Debian, Ubuntu
brew install vips                # macOS, Homebrew
npm start
```

There is nothing to `npm install`. The server listens on `0.0.0.0:4173` by default and finds `vips` on `PATH`. Set `FRAMERINSE_VIPS_DIR` to a folder that holds both tools to use another copy.

From a phone on the same network, open `http://SERVER-ADDRESS:4173`. Pick a photo, add covers if needed, and tap **Scrub photo**.

Environment:

| Variable | Default | Does |
|----------|---------|------|
| `FRAMERINSE_HOST` | `0.0.0.0` | Bind address. `npm run start:local` binds `127.0.0.1`. |
| `FRAMERINSE_PORT` | `4173` | Port. |
| `FRAMERINSE_DATA_DIR` | `$XDG_STATE_HOME/framerinse` | Database and job files. Created with mode `0700`. |
| `FRAMERINSE_JOB_TTL_MINUTES` | `60` | Minutes before a job is deleted. |
| `FRAMERINSE_MAX_TOTAL_MB` | `2048` | Cap on stored job bytes. Uploads past it get `507`. |
| `FRAMERINSE_VIPS_DIR` | none | Folder with `vips` and `vipsheader`. |

The server accepts files up to 100 MB and 100 megapixels. It reads the size from the file header before decoding any pixel. Uploads must be `image/*` or `application/octet-stream`. A browser request from another site gets `403`.

There is no login. Anyone who can reach the port can use the server. Keep the port on a private network, or bind `127.0.0.1`.


## Command line

```sh
node cli.mjs clean IMG_0042.HEIC -o share.jpg --cover 120,80,300,60
node cli.mjs check share.jpg
```

`npm link` puts the tool on `PATH` as `framerinse`.

| Command | Does |
|---------|------|
| `clean IN [-o OUT]` | Rotates, resizes, paints covers and re-encodes, then runs the byte check. Writes the file only when the check passes. Never overwrites an existing file. |
| `check FILE` | Lists the metadata the file carries, and exits 4 if it carries any. |

Options for `clean`: `--format jpeg|png|webp`, `--max-size 1080|2048|4096`, `--quality 65-100`, `--cover x,y,w,h` (repeatable; pixels of the upright photo, from its top-left corner), `--decoy`, `--json`.

Exit codes: 0 done, 1 failed, 2 usage error, 4 `check` found metadata. Work files go in a private folder under `$TMPDIR` that is removed when the command ends.


## Metadata policy

- The decoder is picked from the file's first bytes, and must match what libvips reads.
- After conversion to 8-bit sRGB, the pixels are written out as bare bytes and read back as a new image. No metadata field reaches the encoder.
- `src/verify.js` accepts only the structures needed to show the image, and refuses EXIF, XMP, IPTC, ICC profiles, comments, text, timestamps, thumbnails and unknown chunks. A file that fails is not served.
- `--decoy` or **Add a decoy** adds four EXIF fields to a JPEG: a fixed make and model, and a day-precision date at a fixed time. It is off by default. PNG and WebP refuse it. The fields are described in `src/decoy.js`.

Removing metadata does not make a photo anonymous. Faces, reflections, documents and places can still identify a person or a location.


## Storage

Each job holds the original, a small preview and the latest output. A job is deleted after its TTL, or at once with **Clear everything**. An existing data folder is used only when the current user owns it. The server refuses to start on a folder that someone else owns.


## Running under systemd

When `NOTIFY_SOCKET` is set, the server runs `systemd-notify --ready` once it listens. Use `Type=notify` and `NotifyAccess=all` in the unit. Without `NOTIFY_SOCKET`, nothing happens.


## Build

Nothing is built. The checks are:

```sh
npm test        # node --test
npm run check   # node --check on each module, then node --test
```


## License

MIT, see [LICENSE](LICENSE).
