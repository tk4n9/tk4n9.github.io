# tk4n9.github.io

Redirects every page to [tk4n9.com](https://tk4n9.com/), keeping the path
(`tk4n9.github.io/cv/` goes to `tk4n9.com/cv/`).

GitHub Pages cannot send HTTP redirects, so `index.html` and `404.html`
redirect in the browser with `location.replace`, plus a meta refresh to the
home page when JavaScript is off. The canonical link points search engines at
tk4n9.com.
