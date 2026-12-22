# Ilokano translator

Translates between English and Ilokano, in both directions. It runs on your own computer and answers through a small API.

It was meant to become **KAILIAN**, an app for learning Ilokano with a leaderboard. The translator works, the app around it stayed a design.

Written by hand in April and May 2024. The translating is done by two ready-made models from the University of Helsinki, [opus-mt-en-ilo](https://huggingface.co/Helsinki-NLP/opus-mt-en-ilo) and [opus-mt-ilo-en](https://huggingface.co/Helsinki-NLP/opus-mt-ilo-en).

![A request with "good morning" on the left, the answer "nasayaat nga agsapa" on the right](docs/request.png)

## Examples

| In | Out |
| --- | --- |
| good morning | nasayaat nga agsapa |
| Where is the market? | Sadino ti paglakuan? |
| Agyamanak unay | Thank you very much |
| Mangantayon | Let's Eat |

## Run it

You need [Python 3](https://www.python.org/downloads/), [Git](https://git-scm.com/downloads) and [Git LFS](https://git-lfs.com). The two models are about 500 MB, and "Download ZIP" would leave them out.

1. Run `git lfs install` once, then clone this repo and open a terminal in its folder.
2. Install what it needs. PyTorch is big, so this takes a while:
   ```
   pip install flask flask-cors torch transformers sentencepiece sacremoses
   ```
3. Start it. Loading the models takes a few seconds:
   ```
   python -m flask --app app run
   ```
   (`run.py` starts it too, but it is tied to the address of my old computer.)
4. Open `asd.rest` in VS Code with the [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) extension and click **Send Request**.

## The API

`POST http://localhost:5000/translate`

| Field | |
| --- | --- |
| `text` | what to translate |
| `target_language` | `ilo` for English to Ilokano, `en` for Ilokano to English |

The answer is `{"translated_text": "..."}`.

## What is where

| Folder | |
| --- | --- |
| `app/` | the API, in Flask |
| `models/` | the two models |
| `website/` | the design for KAILIAN: home, about us, leaderboard, log in. Not connected to the translator yet. |
| `.basura/` | first tries (basura means trash) |

<img src="docs/login.png" width="620" alt="The design of KAILIAN's log-in page, with a guide in glasses pointing up">
