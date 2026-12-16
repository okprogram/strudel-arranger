# Strudel Arranger

A timeline, beat grid, recorder and project library for [Strudel](https://strudel.cc) live coding.

**Open it: https://okprogram.github.io/strudel-arranger/**

The whole song is one Strudel script. Put `_` in front of a label to mute a pattern, record that as a timeline,
tap beats on a grid of pads, and export the song as audio or as plain Strudel code that also runs on strudel.cc.
Projects are kept in the browser. "Your other devices" in the project menu gives you a personal link that keeps the
same projects on every device that opens it, with no account.

## What is in this folder

- `index.html` is the app. Its own code is readable in that file.
- `vendor.*.js` holds the libraries it is built on (Strudel, CodeMirror, acorn, noble-curves, qrcode-generator).
- `kit.*.js` is a small built-in drum kit, so there is sound before the online sample library has loaded.

To update the site, replace these files with a newer build.

## Licence

Free software under the GNU Affero General Public License, version 3 or later (see `LICENSE`).
Built on Strudel by Felix Roos, Alex McLean and contributors (https://codeberg.org/uzu/strudel) and on CodeMirror.
