# ytheld

Fetch YouTube comments that are held for review, classify their sentiment with
the DeepSeek API, and write the result to an org-mode file.

The report contains `positive`, `neutral`, and `negative` sections with the
number of comments in each heading. The negative section is last and folded by
default:

```org
#+TITLE: Held for review comments
#+STARTUP: showeverything

* positive (4)
...
* neutral (2)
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
- A DeepSeek API key

The Google account you authorize must be able to manage the channel and
moderate its comments. YouTube requires OAuth for `heldForReview`; an API key
alone cannot access these comments.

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

6. Authorize once. This is optional: the first normal run also starts the flow
   automatically when no saved token exists.

   ```sh
   ./ytheld --auth
   ```

   The script opens Google's consent page in your browser and listens on a local
   loopback address. After you approve access, it saves the refresh token to
   `~/.config/ytheld/refresh-token` (mode `0600`) and uses it on subsequent runs.
   The directory is `$XDG_CONFIG_HOME/ytheld` if `XDG_CONFIG_HOME` is set. To use
   a token stored elsewhere, set `YOUTUBE_REFRESH_TOKEN`.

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

```sh
./ytheld VIDEO_ID
```

For example:

```sh
./ytheld dQw4w9WgXcQ -o review.org
```

To fetch held-for-review comments across all videos of a channel, use the
channel ID instead:

```sh
./ytheld --channel-id UCxxxxxxxxxxxxxxxxxxxxxx
```

## Usage

```text
./ytheld --auth
./ytheld VIDEO_ID
./ytheld --channel-id CHANNEL_ID
```

### Options

| Option | Description |
| --- | --- |
| `VIDEO_ID` | YouTube video ID to fetch comments for. Mutually exclusive with `--channel-id`. |
| `--channel-id ID` | Fetch held-for-review comments across all videos of this channel. |
| `--auth` | Run the OAuth flow, save a refresh token, and exit. |
| `-o`, `--output FILE` | Output org file. Default: `held-for-review.org`. |
| `--model NAME` | DeepSeek model. Default: `deepseek-chat`. |
| `--base-url URL` | DeepSeek API base URL. Default: `https://api.deepseek.com`. |

### Environment variables

| Variable | Purpose |
| --- | --- |
| `YOUTUBE_CLIENT_ID` | Client ID of the Desktop app OAuth client. Needed to refresh the token and to authorize. |
| `YOUTUBE_CLIENT_SECRET` | Client secret of that OAuth client. Needed to refresh the token and to authorize. |
| `YOUTUBE_REFRESH_TOKEN` | Optional explicit refresh token; overrides the saved token file. |
| `YOUTUBE_ACCESS_TOKEN` | Optional; use a current access token directly instead of refreshing one. |
| `DEEPSEEK_API_KEY` | DeepSeek API key. Required for classification. |
| `DEEPSEEK_MODEL` | Optional default for `--model`. |
| `DEEPSEEK_BASE_URL` | Optional default for `--base-url`. |

`YOUTUBE_ACCESS_TOKEN` takes precedence over the client ID/secret/refresh-token
combination when both are set.

## Output

For each sentiment section, every comment is shown with its author, date,
comment ID, and text:

```org
* negative (1)
:PROPERTIES:
:VISIBILITY: folded
:END:

** Some Author (2026-12-19)
:PROPERTIES:
:COMMENT_ID: Ugx...
:END:
#+begin_example
Comment text goes here.
#+end_example
```

Comment text is placed in an example block so that org markup inside a comment
is not interpreted. The negative section is folded by default via its
`:VISIBILITY: folded` property. The `(N)` in each heading is the number of
comments in that section.

## How it works

1. `ytheld` obtains a YouTube access token, either from `YOUTUBE_ACCESS_TOKEN`
   or by refreshing it with the client credentials and a refresh token from
   `YOUTUBE_REFRESH_TOKEN` or the saved token file. If no refresh token exists,
   it runs the browser authorization flow first.
2. It pages through `commentThreads.list` with `moderationStatus=heldForReview`
   for the requested video or channel.
3. It sends each comment to DeepSeek and asks for a JSON response classifying
   the sentiment as `positive`, `neutral`, or `negative`. Failed or ambiguous
   responses fall back to `neutral`.
4. It writes the org-mode report.

`./ytheld --auth` uses the OAuth 2.0 Authorization Code flow with PKCE and a
loopback redirect URI on `127.0.0.1`, which is why the OAuth client must be of
type **Desktop app**.

## Security

Held-for-review comments are not public, and access tokens, refresh tokens, and
API keys grant access to your channel and DeepSeek account. Do not commit any of
these credentials or generated `.org` reports to version control. The saved
refresh token lives outside the repository at
`~/.config/ytheld/refresh-token` with mode `0600`. The included `.gitignore`
excludes the default report file and common local environment and cache files.

## License

Copyright (C) 2026 Reto Hubmann ([@steckerhalter](https://github.com/steckerhalter)).

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

See [LICENSE](LICENSE) for the full license text.
