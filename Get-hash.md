`Mirror` internally performs a character conversion of GitHub API token, which solves the problem of being deleted the token after uploading it to GitHub accidentally

Here are the steps to get `hash`

1. get GitHub API [token](https://github.com/LoeiFy/Mirror/wiki/Token)
2. get your `hostname`. example `https://mirror.am0200.com` hostname is `mirror.am0200.com`
3. open [Mirror](https://mirror.am0200.com/), and chrome `Developer tool`
4. on `console` tab, input `window.encrypt('your token', 'your hostname')`

![example](https://user-images.githubusercontent.com/2193211/54478294-7689cc00-484b-11e9-9f45-8157cf92d180.png)

The result is the `hash` string