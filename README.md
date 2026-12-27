# Marty

A pixel-art companion for the ChatGPT desktop app. Marty bobs along in cyan headphones, peers over his shades to review your work, and occasionally drops them.

[Download Marty for desktop](https://raw.githubusercontent.com/Tapuz97/marty-pet/main/Marty.zip) · [PNG sprite sheet](https://raw.githubusercontent.com/Tapuz97/marty-pet/main/spritesheet.png) · [Lossless WebP](https://raw.githubusercontent.com/Tapuz97/marty-pet/main/spritesheet.webp)

| Idle | Moving right | Moving left |
| :---: | :---: | :---: |
| ![Marty breathing](previews/01-Idle.gif) | ![Gliding right](previews/02-Move-Right.gif) | ![Gliding left](previews/03-Move-Left.gif) |
| **Greeting** | **Jumping** | **Blocked** |
| ![Double bounce](previews/04-Greet.gif) | ![Jump and landing](previews/05-Jump.gif) | ![Looking for the missing shades](previews/06-Failed.gif) |
| **Waiting for input** | **Working** | **Reviewing** |
| ![Tilting to listen](previews/07-Waiting.gif) | ![Scanning in place](previews/08-Working.gif) | ![Squinting over the shades](previews/09-Review.gif) |

## Install on Windows

1. Download [Marty.zip](https://raw.githubusercontent.com/Tapuz97/marty-pet/main/Marty.zip) and extract it.
2. Copy the included `marty` folder into `%USERPROFILE%\.codex\pets\`. If you set `CODEX_HOME`, use the `pets` folder under that location instead.
3. Make sure `pet.json` and `spritesheet.webp` sit directly inside `pets\marty\`.
4. In ChatGPT, open **Settings → Pets**, select **Refresh**, then choose **Marty**. Use **Show pet** if the floating companion is hidden.

The desktop package reads its sprite locally. For the web picker, download the [transparent PNG](https://raw.githubusercontent.com/Tapuz97/marty-pet/main/spritesheet.png) and use **Upload pet** where available.

## Sprite layout

The PNG and WebP contain identical artwork. Each sheet is 1536 × 1872 pixels, with eight columns and nine rows of 192 × 208 cells. The 57 animation frames run left to right. The remaining 15 cells are transparent.

[ChatGPT Pets guide](https://learn.chatgpt.com/docs/pets) · [Desktop package format](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md) · [Animation timing](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/animation-rows.md)
