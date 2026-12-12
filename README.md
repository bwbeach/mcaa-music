# mcaa-music

Website to access practice recordings for the Maui Choral Arts Association.

The site is hosted at Cloudflare at [mcaa-music.org](https://mcaa-music.org).

## Goals

The primary goal of this website is to be SIMPLE.  We want to make it
really easy for non-computer-literate people to use it from their phone
and play the practice recordings.

Secondary goals are to allow people to:

 - Change the playback speed.
 
## Style

The design of the site is simple and consistent.  The flow is a menu
tree.  The links look like buttons.

Controls for playback also look like buttons.

As much as possible, the site:

 - is purely static HTML, with minimal Javascript
 - uses semantic HTML elements
 - avoids extraneous `div` elements
 - avoids extraneous `class` attributes

## Data Flow

The music is kept in MCAA's Google Drive.  The code and related files, such as 
this one, are kept in Github.

```mermaid
flowchart TD
   googleDrive[(MCAA Google Drive<br>Concert &gt; Choral Tracks)]
   r2Bucket[(R2 Bucket at Cloudflare<br>mcaa-music)]
   organize("organize.py")
   names@{ shape: doc, label: "songs.json<br>Song and File Names<br>(checked into repo)" }
   dist@{ shape: docs, label: "dist<br>static site" }
   localTracks@{ shape: docs, label: "Tracks: Local Copy<br>music/" }
   toUpload@{ shape: docs, label: "Tracks: to upload<br>to_upload/" }
   cyberduck1(Cyberduck)
   syncUp(sync_up.py)
   
   generate("generate.py")
   static@{ shape: docs, label: "Static Files<br>(in repo)" }
   template@{ shape: docs, label: "Templates<br>(in repo)" }

   googleDrive --> cyberduck1
   cyberduck1 --> localTracks
   localTracks --> organize
   organize --> names
   organize --> toUpload
   toUpload --> syncUp
   syncUp --> r2Bucket
   names --> generate
   static --> generate
   template --> generate
   generate --> dist
```

### Copying music

I use Cyberduck by hand to sync the music files down from Google Drive into the `music` folder.

The program `sync_up.py` copies the files up to the to the `mcaa-music` bucket in R2.

Starting in 2026, the folder "0 - ALL Files from Chorus Connection" is synced to `music/AllFiles`,
which then goes to `AllFiles` in R2.

For Spring of 2027, there is no "All Files" folder, so I'm going back to pulling from "ByPiece".

### Generating `songs.json`

Run by hand after copying music.

 - `tools/organize.py`
 - commit the change to git
 
### Generating the website

For local development:

 - `./build.sh --local && open dist/index.html`
 
For Cloudflare/Github to run during deployment:

 - `./build.sh`
 
### Uploading to Chorus Connection

For each song:

 - TO DO

## Development

### Setting up Python

```bash
uv venv --python 3.14
uv pip install -r requirements.txt
```

Have this environment active when starting emacs, so it can find ruff.

TODO: document emacs settings for python lsp mode

### Mermaid Diagrams

I'm sticking with free tools that run locally.  To edit mermaid diagrams, I install 
the mermaid CLI locally, copy the file to an `.mmd` file, edit with emacs, use `mmdc` 
to create a PNG file, and then look at the file.

## Setting up on Cloudflare

Cloudflare docs:

 - [Git Integration](https://developers.cloudflare.com/pages/get-started/git-integration/)
 - [Functions](https://developers.cloudflare.com/pages/functions/get-started/)

Updates:

 - Created `wrangler.jsonc` based on error message suggestion during deploy.
 - Set name in `wrangler.jsonc` to `mcaa-music`, as suggested by error message
 - Set assets dir to build output dir: `npx wrangler deploy --assets ./dist/`
 
### Setting up R2 Storage

#### R2

 - Turned on R2 storage for my account
 - Created a bucket called `mcaa-music` in the Western North America region.
 - Create an access key with read/write access to the one bucket
 - Account id is: `fdd3cf56706534b30dee40ec7465bace`
 - Endpoint is: `https://fdd3cf56706534b30dee40ec7465bace.r2.cloudflarestorage.com` 
 - Set path to `mcaa-music` (no leading `/`)
 
#### Cyberduck to upload files

 - "Open Connection" didn't work
 - creating a new bookmark did work, using the hostname, access key, and secret
 - using an access key restricted to one bucket didn't work, using one with full access
 
#### Cloudflare

Add stanza to `wrangler.jsonc`:

```json
    "r2_buckets": [
        {
            "binding": "music",
            "bucket_name": "mcaa-music"
        }
    ]
```

# TO DO

 - `--delete` option for `sync_up.py`
 - factor out `clean_key`; make file rearranger
 - extend `sync_up.py` to also sync down, then rename it
 - add package info to `sync_up.py`, instead of requirements.txt
 - handle solo and descant parts
