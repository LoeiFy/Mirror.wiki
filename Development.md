### Start

0. Fork and install modules `$ npm install`

1. Get your [token](https://github.com/LoeiFy/Mirror/wiki/Token)

2. Copy `src/config.sample.js` to `src/config.js`, and set the values

### Development

The files

```
├── LICENSE
├── README.md
├── bin
│   ├── mirror.js               /* node cli */
│   └── zip.js
├── dist                        /* build files */
│   ├── build.4ba29b9e.js
│   ├── favicon.ico
│   └── index.html
├── package.json
├── postcss.config.js
├── release
│   └── mirror.zip
├── src
│   ├── api                     /* GrapgQL API request */
│   │   ├── comments.js
│   │   ├── error.js
│   │   ├── fetcher.js
│   │   ├── index.js
│   │   ├── issue.js
│   │   ├── issues.js
│   │   └── user.js
│   ├── config.js               /* the config */
│   ├── config.sample.js
│   ├── favicon.ico
│   ├── index.html
│   ├── index.js                /* main entry */
│   ├── observer
│   │   ├── diff.js
│   │   └── index.js
│   ├── router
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
│   ├── switch
│   │   ├── index.js
│   │   └── sleep.js
│   ├── template
│   │   ├── comments.js
│   │   ├── filter.js
│   │   ├── footer.js
│   │   ├── index.js
│   │   ├── issue.js
│   │   ├── issues.js
│   │   ├── time.js
│   │   ├── title.js
│   │   └── user.js
│   └── util
│       └── index.js
└── webpack.config.js

12 directories, 53 files
```

### Local test

```bash
$ npm start
```

Local server: http://127.0.0.1:1234

You can change the `port` in `package.json`

### Build

```bash
$ npm run build
```