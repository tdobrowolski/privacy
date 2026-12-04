# Privacy policies

Privacy policies for my apps, served by GitHub Pages at
<https://tdobrowolski.github.io/privacy/>.

| App | URL |
| --- | --- |
| MyVoice (Android) | <https://tdobrowolski.github.io/privacy/myvoice/> |

Plain HTML, no build step. Pages deploys `main` from the repository root.

## Adding a policy

1. Copy `myvoice/` to a new folder named after the app and replace its text and `icon.png`.
2. Add it to the list in `index.html` and to the table above.
3. Store forms get the URL **with the trailing slash**; without it Pages answers with a redirect first.

## Preview locally

The pages use relative paths, so serve the parent folder to get the same URLs as on Pages:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory ..
```

Then open <http://127.0.0.1:8000/privacy/myvoice/>.

## License

Text and pages © Tobiasz Dobrowolski. Poppins is used under the SIL Open Font License
(`assets/fonts/OFL.txt`).
