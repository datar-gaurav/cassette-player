# Cassette

A retro cassette player for the web that plays YouTube music, for the nostalgia
of pressing Play on a tape deck.

Live: https://www.gauravdatar.com/lab/cassette/

## Run it
It is a static page with no build step:

```bash
python3 -m http.server 8000
```
Open http://localhost:8000.

## Notes
- Music streams through the YouTube IFrame Player API. No audio is included, and
  the [YouTube Terms of Service](https://www.youtube.com/t/terms) apply.
- Tailwind CSS and fonts load from public CDNs.
- The default tape and title are personal picks; change them in `index.html`.

## License
[MIT](LICENSE)
