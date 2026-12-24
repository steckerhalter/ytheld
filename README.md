# ytheld

Fetch YouTube comments that are held for review, optionally rate their
sentiment and constructiveness with the DeepSeek API, and write the result to an
org-mode file. When available, the video's transcript is fetched and used as
context for the ratings. Without `-o`, the script only counts and reports the
held comments; it does not call DeepSeek or write a file.

DeepSeek assigns each comment a sentiment score and a constructiveness score,
each from 1 to 10 (1/1 is the worst possible comment, 10/10 the best). The
scores are combined 50/50, rounded, and mapped to a category: 1–3 negative, 4–7
neutral, 8–10 positive.

The report contains `positive`, `neutral`, and `negative` sections with the
number of comments in each heading. At startup only the positive section is
expanded; neutral and negative are folded, and negative is last. Each comment's
text is under a folded `comment` child heading, so it must be unfolded
explicitly:

```org
#+TITLE: Held for review comments
#+STARTUP: overview nohidedrawers

* positive (4)
:PROPERTIES:
:VISIBILITY: all
:END:
...
* neutral (2)
:PROPERTIES:
:VISIBILITY: folded
:END:
...
* negative (3)
:PROPERTIES:
:VISIBILITY: folded
:END:
...
```

`ytheld` is a single Python script that uses only the standard library, so there
are no packages to install.

## Requirements

- Python 3.7 or newer
- A Google Cloud project with the **YouTube Data API v3** enabled
- An OAuth 2.0 client of type **Desktop app**, authorized with the
  `youtube.force-ssl` scope
- A DeepSeek API key (only needed when writing a report with `-o`)
- A local `mail` or `mailx` command for notifications

The Google account you authorize must be able to manage the channel and
moderate its comments. YouTube requires OAuth for `heldForReview`; an API key
alone cannot access these comments. Video transcripts are fetched through the
same OAuth authorization; tracks that the authorized channel cannot access are
skipped, and auto-generated captions are used when YouTube exposes them.

## Setup

### 1. Google OAuth client

1. Create or select a project in the
   [Google Cloud Console](https://console.cloud.google.com/).
2. Enable **YouTube Data API v3** under *APIs & Services → Library*.
3. Configure the OAuth consent screen and add the scope
   `https://www.googleapis.com/auth/youtube.force-ssl`.
4. Under *APIs & Services → Credentials*, create an OAuth client ID of type
   **Desktop app**.
5. Export the client ID and secret:

   ```sh
   export YOUTUBE_CLIENT_ID='your-client-id.apps.googleusercontent.com'
   export YOUTUBE_CLIENT_SECRET='your-client-secret'
   ```

6. Authorize once:

   ```sh
   ./ytheld --auth
   ```

   The script opens Google's consent page in your browser and listens on a local
   loopback address. After you approve access, it saves the refresh token to
   `~/.config/ytheld/refresh-token` (mode `0600`) and uses it on subsequent runs.
   The directory is `$XDG_CONFIG_HOME/ytheld` if `XDG_CONFIG_HOME` is set. To use
   a token stored elsewhere, set `YOUTUBE_REFRESH_TOKEN`. Browser authorization
   is never started automatically, so run `./ytheld --auth` explicitly before
   using the systemd timer.

If the OAuth consent screen is still in **Testing**, add your Google account as
a test user. Refresh tokens for apps in testing mode expire after seven days;
publish the app (or use an internal app in a Workspace organization) for
long-lived tokens. If a saved token is revoked or otherwise invalid, run
`./ytheld --auth` again to replace it.

### 2. DeepSeek API key

Create a key in the [DeepSeek platform](https://platform.deepseek.com/) and
export it:

```sh
export DEEPSEEK_API_KEY='your-key'
```

### 3. Run it

Create a report (which also rates the comments) by passing `-o`:

```sh
./ytheld VIDEO_ID -o review.org
```

For example:

```sh
./ytheld dQw4w9WgXcQ -o review.org
```

To fetch held-for-review comments across all videos of a channel, use the
channel ID instead:

```sh
./ytheld --channel-id UCxxxxxxxxxxxxxxxxxxxxxx -o review.org
```

For several channels, create `~/.config/ytheld/channels` as a plaintext file
with one channel ID per line and run:

```sh
./ytheld -o review.org
```

That default file (or `.channels` in the same directory) is used when no
`VIDEO_ID`, `-c`/`--channel-id`, or `-f`/`--channels-file` is given. Use `-f` to
point at another file; the CLI option overrides the default. Blank lines and
lines starting with `#` are ignored. Without `-o`, the script only counts held comments; see
[Status and notifications](#status-and-notifications).

## Usage

```text
./ytheld --auth
./ytheld --video-id VIDEO_ID
./ytheld --channel-id CHANNEL_ID
./ytheld --output REPORT.org
./ytheld --channels-file CHANNELS_FILE
./ytheld --channels-file CHANNELS_FILE --output REPORT.org
./ytheld --approve-comment COMMENT_ID
./ytheld --reject-comment COMMENT_ID
```

Copy a reviewed comment's `:COMMENT_ID:` from the org file to act on it.
`--approve-comment` (`-a`) sets its moderation status to `published`, removing
it from held for review and making it public; `--reject-comment` (`-r`) sets it
to `rejected`, hiding it. Both flags can be repeated or take comma-separated
IDs, and they need only the YouTube credentials—not `DEEPSEEK_API_KEY`.

### Options

| Option | Description |
| --- | --- |
| `VIDEO_ID` | YouTube video ID to fetch comments for. Positional alternative to `--video-id`. |
| `--video-id VIDEO_ID` | YouTube video ID to fetch comments for. Mutually exclusive with `-c`/`--channel-id`. |
| `-c`, `--channel-id ID` | Fetch held-for-review comments across all videos of this channel. |
| `-f`, `--channels-file FILE` | Read channel IDs from FILE, one per line; defaults to `~/.config/ytheld/channels` (or `.channels` there). |
| `--auth` | Run the OAuth flow, save a refresh token, and exit. |
| `-a`, `--approve-comment ID` | Approve comment(s), removing them from heldForReview. |
| `-r`, `--reject-comment ID` | Reject comment(s), hiding them from the channel or video. |
| `-o`, `--output FILE` | Write the org report to FILE and rate the comments. Without it, only the status is reported. |
| `--model NAME` | DeepSeek model. Default: `deepseek-chat`. |
| `--base-url URL` | DeepSeek API base URL. Default: `https://api.deepseek.com`. |
| `--caption-lang LANG` | Prefer captions in this language (for example `en` or `de`). Default: first available track. |
| `--no-transcript` | Skip fetching and using video transcripts. |

### Environment variables

| Variable | Purpose |
| --- | --- |
| `YOUTUBE_CLIENT_ID` | Client ID of the Desktop app OAuth client. Needed to refresh the token and to authorize. |
| `YOUTUBE_CLIENT_SECRET` | Client secret of that OAuth client. Needed to refresh the token and to authorize. |
| `YOUTUBE_REFRESH_TOKEN` | Optional explicit refresh token; overrides the saved token file. |
| `YOUTUBE_ACCESS_TOKEN` | Optional; use a current access token directly instead of refreshing one. |
| `DEEPSEEK_API_KEY` | DeepSeek API key. Required only when `-o` is used. |
| `DEEPSEEK_MODEL` | Optional default for `--model`. |
| `DEEPSEEK_BASE_URL` | Optional default for `--base-url`. |

`YOUTUBE_ACCESS_TOKEN` takes precedence over the client ID/secret/refresh-token
combination when both are set.

## Status and notifications

In fetch mode (`VIDEO_ID`, `-c`, or `-f`), the exit status is the number of held
comments: 0 when there are none, 5 when there are five. Values above 255 are
capped at 255. A fatal error also exits nonzero.

`ytheld` remembers, per target (video, channel, or channels file), the
held-comment IDs it last notified in `~/.config/ytheld/state.json` (mode
`0600`). It sends a local mail to the current Unix user using `mail` or `mailx`
only when that set changes; the subject is `ytheld: N held comment(s)` and the
body contains the count. No mail is sent when the set is unchanged, when there
are no held comments, or for `--auth`, `-a`, and `-r`. The state is updated
after a successful mail delivery, so a failed send is retried on the next run;
an empty held set clears the target's entry. If no mail command is available, a
warning is printed and the exit status is still the held count. Delete the state
file to force the next run to notify again.

Without `-o`, `ytheld` stops after counting; it does not call DeepSeek or fetch
video titles or transcripts. With `-o`, it rates the comments, writes the org
file, and still exits with the held count.

## Output

For each sentiment section, every comment is shown with its author, date,
comment ID, scores, video ID, video title, video link, and text:

```org
* negative (1)
:PROPERTIES:
:VISIBILITY: folded
:END:

** Some Author (2026-12-19)
:PROPERTIES:
:COMMENT_ID: Ugx...
:SENTIMENT_SCORE: 2
:CONSTRUCTIVENESS_SCORE: 1
:VIDEO_ID: dQw4w9WgXcQ
:VIDEO_TITLE: Example video title
:END:
Video: [[https://www.youtube.com/watch?v=dQw4w9WgXcQ][dQw4w9WgXcQ]]
*** comment
:PROPERTIES:
:VISIBILITY: folded
:END:
#+begin_example
Comment text goes here.
#+end_example
```

Comment text is placed in an example block under a folded `comment` child
heading, so org markup inside a comment is not interpreted and the text stays
hidden until that child heading is unfolded. `#+STARTUP: overview nohidedrawers`
folds the top-level sections while keeping property drawers visible; the
per-section `:VISIBILITY:` properties open positive and keep neutral and negative
folded. The `(N)` in each heading is the number of comments in that section.

When using `-f`/`--channels-file`, each channel gets its own top-level heading
using the channel title, with the channel ID in a property; the sentiment
sections are nested under it:

```org
* Channel name
:PROPERTIES:
:CHANNEL_ID: UCxxxxxxxxxxxxxxxxxxxxxx
:VISIBILITY: all
:END:

** positive (3)
...
** neutral (1)
...
** negative (2)
...
```

Each channel's positive section is open at startup, its neutral and negative
sections are folded, and each comment's text remains folded under its `comment`
child heading.

## How it works

1. `ytheld` obtains a YouTube access token, either from `YOUTUBE_ACCESS_TOKEN`
   or by refreshing it with the client credentials and a refresh token from
   `YOUTUBE_REFRESH_TOKEN` or the saved token file. If no refresh token exists,
   it exits and asks you to run `./ytheld --auth`; it never starts the browser
   flow automatically.
2. It pages through `commentThreads.list` with `moderationStatus=heldForReview`
   for the requested video or channel, or for the channels in
   `~/.config/ytheld/channels` when no target is given. With `-f` it repeats
   this for every channel in the specified file. When `-o` is given, it also
   uses `channels.list` to look up channel titles and looks up the title of each
   video.
3. When `-o` is given, it looks up the caption tracks for each video with
   `captions.list`, chooses one, and downloads it with `captions.download`.
4. When `-o` is given, it sends each comment, its video title, and the
   transcript to DeepSeek and asks for JSON containing a sentiment score and a
   constructiveness score, both from 1 to 10. Missing or unparseable scores fall
   back to 5/5, which is neutral.
5. When `-o` is given, it combines the scores 50/50, rounds the result, assigns
   the comment to `negative`, `neutral`, or `positive`, and writes the org-mode
   report with both scores as properties.

Transcripts are truncated to 100,000 characters and are used only as rating
context; they are not written to the org file. If a video has no accessible
captions, ratings fall back to the title and comment. The rating prompt treats
sarcasm, backhanded compliments, dismissive remarks, and hidden ad hominem
attacks (such as telling the creator to stop and "enjoy nature") as reasons for
low scores rather than defaulting short comments to neutral.

`./ytheld --auth` uses the OAuth 2.0 Authorization Code flow with PKCE and a
loopback redirect URI on `127.0.0.1`, which is why the OAuth client must be of
type **Desktop app**.

## Run hourly with systemd

The repository includes `systemd/ytheld.service` and `systemd/ytheld.timer`. The
timer runs the service every hour, and the service executes:

```text
ytheld --output ~/Sync/notes/held.org
```

The service uses the default channel list at
`~/.config/ytheld/channels` (or `.channels` there). The unit uses
`%h/code/ytheld/ytheld`; adjust the path if the repository is elsewhere.

The service reads its credentials from `~/.config/ytheld/env` in systemd
`EnvironmentFile` format (no `export`). Create that file with mode `0600`:

```sh
mkdir -p ~/.config/ytheld
cat > ~/.config/ytheld/env <<'EOF'
YOUTUBE_CLIENT_ID=your-client-id.apps.googleusercontent.com
YOUTUBE_CLIENT_SECRET=your-client-secret
DEEPSEEK_API_KEY=your-key
EOF
chmod 600 ~/.config/ytheld/env
```

The saved refresh token in `~/.config/ytheld/refresh-token` is used
automatically. Run `./ytheld --auth` once before enabling the timer so that file
exists. Token refresh retries transient network errors with backoff (about 30
seconds total), which covers network setup after resuming from sleep. Install
and start the timer with:

```sh
mkdir -p ~/.config/systemd/user
cp systemd/ytheld.service systemd/ytheld.timer ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now ytheld.timer
```

Check it with `systemctl --user list-timers ytheld.timer` and
`journalctl --user -u ytheld.service`. The service's `ExecStart` is prefixed with
`-` so systemd does not treat the nonzero held-comment status as a failure.

## Security

Held-for-review comments are not public, and access tokens, refresh tokens, and
API keys grant access to your channel and DeepSeek account. Do not commit any of
these credentials or generated `.org` reports to version control. The saved
refresh token lives outside the repository at
`~/.config/ytheld/refresh-token` with mode `0600`; the notification state with
held comment IDs lives at `~/.config/ytheld/state.json` with mode `0600`. The
included `.gitignore` excludes the default report file and common local
environment and cache files.

## License

Copyright (C) 2026 Reto Hubmann ([@steckerhalter](https://github.com/steckerhalter)).

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

See [LICENSE](LICENSE) for the full license text.
