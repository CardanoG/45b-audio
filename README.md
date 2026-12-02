# 45b.cz audio

Daily Czech audio briefings for https://45b.cz, made in NotebookLM.

- `.github/workflows/notebooklm-audio.yml` runs every day at 07:00 Prague time. It signs in with the
  dedicated Google account's master token (secret `NOTEBOOKLM_MASTER_TOKEN_JSON`), generates the
  Cardano + Midnight and Makro audio with `tools/generate_audio.py` from CardanoG/cardano-cesky and
  publishes them.
- The `audio` branch holds only today's files and `audio.json`. It is re-created on every run, so older
  audio and its history disappear. GitHub Pages serves it at https://cardanog.github.io/45b-audio/.
- The website reads `audio.json` when it renders its pages and shows players only for the matching day.
