# adventofcode

- `.idea/icon.svg` is tracked on purpose: JetBrains IDEs read it as the project icon. `.gitignore` uses `.idea/*` plus `!.idea/icon.svg` so it stays included; don't change it back to `.idea`.
- `docs/assets/icon.png` is the 512px README render of that SVG (`qlmanage -t -s 512 -o <dir> .idea/icon.svg`). Regenerate it if the SVG changes.
