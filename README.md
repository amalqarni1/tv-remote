# TV remote

A web remote for LG webOS smart TVs (2014 and newer). Open the page on a phone or computer on the same Wi‑Fi as the TV, enter the TV's IP address, and accept the pairing prompt on the TV.

The first time you use it in a browser, open `https://<TV-IP>:3001` and accept the certificate warning (the TV uses a self-signed certificate), then come back and press Connect.

Everything runs in your browser: commands go straight from the page to the TV on your local network.

## Similar film finder

`films.html` lists 20 films similar to one you name, with cover, year, genre and a one-line description. It uses [TMDB](https://www.themoviedb.org/settings/api): paste a free API key the first time. The key is kept only in that browser.
