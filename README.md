# 🧪 ARA 5542 · Chronicler · Water Quality

[![CI](https://github.com/allyxzs/ara5542/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5542/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5542/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5542/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5542/)

## About
A local-first, trilingual water agent for **Water Quality** in the **Chronicler** role. Run the day: timeline, welcome and plan B.

- 🧪 Water Quality basics
- 🧪 Weekly Water Quality plan
- 🧪 Water Quality checklist
- 🧪 Water Quality notes

## Screenshot
![ARA 5542 screenshot](docs/screenshot.png)

## Demo
![ARA 5542 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Educational tool only: general guidance that does not replace official agencies and professionals.

## Development
Crystal is the primary language: the tested core lives in `src/ara5542.cr` with specs in `spec/ara5542_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
