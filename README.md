# Lyrics to Song: agent skill and MCP server

Have the lyrics in your chat sung as a full song, from ChatGPT, Claude, Claude Code, Cursor or another AI app.

This repository holds the agent skill and setup guide for [SingTheLyrics](https://singthelyrics.com), a lyrics to song website. The skill tells your agent how to lay out the lyrics, describe a style, ask you before it sings and hand you the links. The singing itself runs on the hosted SingTheLyrics service.

## What you get back

- One full song in two versions, usually in about a minute
- A link to each version that opens for you, logged in
- The song in [My songs](https://singthelyrics.com/my-songs), next to the ones you made on the website

## Set up

### 1. Connect the MCP server

- **Address:** `https://singthelyrics.com/api/mcp` (Streamable HTTP)
- **Login:** OAuth. Your app opens a browser, you log in to SingTheLyrics and press Allow. There is no API key.

Claude Code:

```bash
claude mcp add --transport http singthelyrics --scope user https://singthelyrics.com/api/mcp
```

Then type `/mcp`, pick singthelyrics and log in from its menu.

Cursor, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "singthelyrics": {
      "url": "https://singthelyrics.com/api/mcp"
    }
  }
}
```

The steps for ChatGPT, Claude and other apps are on the [setup page](https://singthelyrics.com/mcp). Not every ChatGPT account has the option to add one.

### 2. Add the skill

```bash
npx skills add singthelyrics/lyrics-to-song
```

Or copy `skills/lyrics-to-song` into your app's skills folder. For Claude Code that is `~/.claude/skills/`.

## Try it

> Sing the lyrics above with SingTheLyrics. Slow acoustic folk, female voice. Show me the final words first and wait for my yes.

> Help me write a short birthday song for my sister Ana. She's turning 30 and burns the toast every morning. When I'm happy with the words, sing it with SingTheLyrics as upbeat pop.

> List my last five SingTheLyrics songs with their links, and tell me how many songs I have left.

## MCP tools

| Tool | What it does |
| --- | --- |
| `sing_lyrics` | Starts singing your lyrics. Uses one song from your account |
| `get_song` | Waits for a song and returns its links |
| `list_songs` | Lists your songs, newest first |
| `songs_left` | Tells how many songs you can still make |
| `create_share_link` | Makes one version public and returns its link |

It can't delete songs, buy anything, change your account or use the voices you saved.

## Cost

Songs made here use the songs on your SingTheLyrics account. Your first two are free to play in full and share. After that a pack is $4.90 for 10 songs, and plans start at $9.90 a month for 100 songs. MP3 downloads come with any pack or plan. A song that doesn't get sung isn't counted. See [pricing](https://singthelyrics.com/pricing).

## Limits

- 10 to 5,000 characters of lyrics in one song
- One song at a time
- Artist names in the style are turned down. Describe the sound instead
- It can't copy a singer's voice
- No instrumentals or separate tracks
- Countries and platforms have their own rules about AI music

Please use words you wrote, or words you wrote with your AI.

## Privacy

Lyrics, titles and styles you send are stored in your SingTheLyrics account. See the [privacy policy](https://singthelyrics.com/privacy). To disconnect an app, open [Security in your settings](https://singthelyrics.com/settings/security) and press Disconnect. It loses access right away.

## Other places to use SingTheLyrics

- **Web studio:** [singthelyrics.com](https://singthelyrics.com) — first two songs free with no account or card needed
- **Browser extensions:** [Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/ngakmlpalmbfhdogokhmlhibbclkndba) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/singthelyrics-lyrics-to-song/)
- **Windows app (Microsoft Store):** [SingTheLyrics on Microsoft Store](https://apps.microsoft.com/detail/9P88K667F32R)
- **Browser try-out (Hugging Face Space):** [huggingface.co/spaces/SingTheLyrics/lyrics-to-song](https://huggingface.co/spaces/SingTheLyrics/lyrics-to-song)
- **Browser tool (itch.io):** [singthelyrics.itch.io/lyrics-to-song](https://singthelyrics.itch.io/lyrics-to-song) ([creator profile](https://itch.io/profile/singthelyrics))
- **Telegram bot:** [@SingTheLyricsBot](https://t.me/SingTheLyricsBot)
- **Poe lyric-drafting bot:** [poe.com/SingTheLyrics](https://poe.com/SingTheLyrics)
- **Free songwriting notebook (Notion):** [Songwriting & Lyrics Notebook](https://pyrite-anchovy-cb1.notion.site/Songwriting-Lyrics-Notebook-4434b44f123180ec8848e50f7b26cc11)
- **Free lyric sheet & cover kit (Figma Community):** [Songwriting Lyric Sheet & Cover Kit](https://www.figma.com/community/file/1720073203648057630/songwriting-lyric-sheet-cover-kit) ([creator profile](https://www.figma.com/@singthelyrics))
- **Free songwriting board (Miroverse):** [Songwriting & Lyrics Structure Board](https://miro.com/templates/songwriting-lyrics-structure-board/) ([creator profile](https://miro.com/templates/profile/singthelyrics/))
- **Creator pages:** [Ko-fi](https://ko-fi.com/singthelyrics) · [Gumroad](https://singthelyrics.gumroad.com)

## Links

- [Website](https://singthelyrics.com)
- [MCP setup page](https://singthelyrics.com/mcp)
- Support: support@singthelyrics.com

## License

The skill and documentation in this repository are under the [MIT License](LICENSE). The SingTheLyrics service has its own [terms](https://singthelyrics.com/terms).
