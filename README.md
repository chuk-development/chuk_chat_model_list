# Chuk Chat model list

This repository contains the current list of models available in Chuk Chat.

Based on https://chuk.chat/en/, Chuk Chat is a private AI chat app focused on encrypted chats, no tracking, no data mining, and open-weight models.

Main Chuk Chat repository: https://github.com/chuk-development/chuk_chat

## Models available on Chuk Chat

See [`models_to_include.txt`](./models_to_include.txt) for the current list.

## Standard profile

[`profiles.json`](./profiles.json) sets what "Standard" in the app uses: one
model and an ordered provider chain (OpenRouter endpoint slugs, as in
`wafer/us`). The API server reads this file every 5 minutes, so a push here
changes the model or providers for every app on "Standard". No app update and
no server deploy.

- `model`: a model id that is also in `models_to_include.txt`.
- `providers`: tried in this order. OpenRouter does not go outside the list.
  Slugs the catalog does not list are skipped. If none is left, the server
  picks the cheapest providers that meet `min_tps` and `max_ttft_ms`.
- An invalid file is ignored; the server keeps the last valid copy.

To choose providers, run `scripts/provider_pick.py` in the API server repo
(see its `docs/PROVIDER_PICK.md`).
