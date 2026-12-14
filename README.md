# Leakbot

A Windows music player for your own library, with animated Cover Flow, lyrics search, music video backgrounds, and an optional Discord bot.

**[Download Leakbot for Windows x64](https://github.com/astonat/Leakbot-Downloads/releases/latest)**

## Start listening

1. Download the Windows ZIP under **Assets**. The automatically generated source archives contain only this guide.
2. Extract the entire folder somewhere writable, such as Documents. Keep the folders next to `Leakbot.exe`.
3. Open `Leakbot.exe` and choose a music folder. Local playback needs no bot or account.

This portable build is unsigned. The desktop window uses Microsoft Edge WebView2. For Discord voice, transcoding and video sharing, install FFmpeg and ffprobe on your PATH. Online features depend on the provider and may require your own keys.

## Listen with friends

Select **Join a host with Discord** in Setup. Enter the host’s trusted HTTPS address, then use the pairing code in their server with `/pair` or sign in through Discord if the host offers it. The remote player opens in your browser. Access depends on the host’s permissions. It does not import their library.

To host your own bot, open Settings, add your own Discord bot token and user ID, save, then restart. Hosting is off by default. Configure your HTTPS endpoint and use `/setrole` with a specific role before allowing members. See **Quick Start.txt** for details.

## Keep your data private

Leakbot stores its library, settings and sign-in data locally in the extracted folder. Keep that folder private. Share the original release ZIP only. Back up your data before upgrading and extract new versions into their own folders.
