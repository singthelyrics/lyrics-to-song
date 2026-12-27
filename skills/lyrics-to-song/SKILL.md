---
name: lyrics-to-song
description: Turn lyrics from the chat into a sung song with the SingTheLyrics MCP server. Use when the user wants lyrics, a poem, a letter or a toast sung, asks to hear the words you just wrote together as a song, or asks about songs they made on SingTheLyrics. Not for instrumental music, audio editing, identifying a song, or copying a singer's voice.
license: MIT
compatibility: Needs the SingTheLyrics MCP server (https://singthelyrics.com/api/mcp) and a SingTheLyrics account.
metadata:
  author: SingTheLyrics
  version: "1.0.0"
  homepage: https://singthelyrics.com/mcp
---

# Lyrics to song

SingTheLyrics takes finished lyrics and a style description and returns one full song, sung by an AI voice, in two versions. Each song uses one song from the user's account.

## Before you start

1. Check that the SingTheLyrics tools are there: `sing_lyrics`, `get_song`, `list_songs`, `songs_left`, `create_share_link`.
2. If they are not, ask the user to connect the MCP server at `https://singthelyrics.com/api/mcp`. The steps for each app are at https://singthelyrics.com/mcp. The user logs in on the website and approves the connection there. There is no API key, so never ask for one, and never ask for a password.
3. Use words the user wrote, or words you wrote together. If the lyrics belong to a song that is already out, say so and ask for their own words instead.

## Prepare the lyrics

- Keep the user's words. Suggest changes and let them decide; never change a line without saying so.
- Lyrics can be 10 to 5,000 characters. Around 500 characters makes a song of about a minute and a half.
- Section labels are optional. When you use them, put each on its own line in square brackets: `[Verse 1]`, `[Chorus]`, `[Bridge]`. A poem does not need a chorus.
- Remove everything that should not be sung: Markdown, chord names, stage directions, notes to the user.
- Write repeated lines out in full. "Chorus x2" would be sung as text.
- Write numbers and abbreviations the way they should be sung.

## Describe the style

- One or two lines are enough: genre, mood, instruments, tempo, voice. For example: `warm acoustic folk, fingerpicked guitar, slow, close and quiet`.
- Leave out the names of artists and songs. They are turned down. Describe the sound instead.
- Set `vocal` to `female` or `male` only when the user has a preference.
- With no style, the song comes out as plain pop.

## Ask, then sing

1. Show the final title, lyrics, style and voice in the chat. Say that singing it uses one of their songs. Call `songs_left` first if you don't know how many they have.
2. Wait for a clear yes. One yes covers one song. Ask again before the next one.
3. Call `sing_lyrics` once. If the call times out, send the same arguments again: you get the same song back and no extra song is used.
4. Call `get_song` with the `song_id` until the status is `completed` or `failed`. Most songs take about a minute. Don't start another one while you wait: only one song is sung at a time.
5. If it failed, tell the user why. No song was used. Fix the lyrics or the style with them, then ask before you try again.

## Hand it over

- Give the `listen_url` of both versions with their lengths. These links open for the user only, logged in to SingTheLyrics.
- Make a public link only when the user asks to share. Ask which version, call `create_share_link`, and tell them that anyone with the link can listen and read the lyrics. They can stop sharing on the song page.
- `download_url` is there once the user has bought a song pack or a plan. Without it, say that MP3 downloads need one and give the pricing link once.
- If no songs are left, give the pricing link from the error message and stop.

## Sing it again

- **Another style:** same lyrics, new `style`. It uses another song, so ask first.
- **Same lyrics, same style, one more try:** send a new `request_id`. It also uses another song.
- **An earlier song:** `list_songs` shows the newest first, including songs made on the website.

## Don't promise

- A voice that copies a singer or anyone else.
- An instrumental, separate tracks, or a change to one part of a finished song.
- Rights to publish or sell the song. Countries and platforms have their own rules about AI music.
