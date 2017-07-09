### Start

0. Fork and install modules

```bash
$ npm install
```

1. Get your [token](https://github.com/LoeiFy/Mirror/wiki/Token)

2. Rename `config.sample.js` to `config.js`, and set the values

### Development

The files

```
├── LICENSE
├── README.md
├── config.sample.js            /* the blog config */
├── dist                        /* build files */
│   ├── build.f431db64.js
│   ├── favicon.ico
│   └── index.html
├── favicon.ico
├── mirror.js                   /* node cli */
├── mirror.zip
├── package.json
├── postcss.config.js
├── src                         /* build entry */
│   ├── api                     /* GrapgQL API request */
│   │   ├── comments.js
│   │   ├── error.js
│   │   ├── fetcher.js
│   │   ├── index.js
│   │   ├── issue.js
│   │   ├── issues.js
│   │   ├── loader.js
│   │   └── user.js
│   ├── index.html              /* index template */
│   ├── index.js                /* main entry */
│   ├── router                  /* page router */
│   │   ├── index.js
│   │   └── params.js
│   ├── style                   /* styles(postcss) */
│   │   ├── button.css
│   │   ├── comments.css
│   │   ├── error.css
│   │   ├── footer.css
│   │   ├── index.css
│   │   ├── post.css
│   │   ├── posts.css
│   │   ├── reset.css
│   │   ├── transition.css
│   │   └── user.css
│   ├── svg                     /* icon */
│   │   ├── back.svg
│   │   ├── email.svg
│   │   ├── github.svg
│   │   └── link.svg
│   ├── template                /* html template */
│   │   ├── comments.js
│   │   ├── footer.js
│   │   ├── issue.js
│   │   ├── issues.js
│   │   └── user.js
│   └── util
│       ├── diff.js             /* get object diff */
│       ├── observer.js         /* detect data change */
│       ├── posts.js
│       ├── time.js
│       ├── title.js
│       └── transition.js
├── webpack.config.js
└── zip.js

8 directories, 50 files
```

### Local test

```bash
$ npm start
```

Local server: http://127.0.0.1:1234

You can change the `port` in `webpack.config.js`

### Build

```bash
$ npm run build
```