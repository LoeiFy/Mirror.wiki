You can download the latest release of `Mirror` and configure quickly

Get the latest release [here](https://github.com/LoeiFy/Mirror/raw/master/release/mirror.zip)

### Configure

Open the `index.html`, and modify it

```html
...

<script>
/*
**
** blog config here
** if organization repository, set 'organization' to true
**
** token should be separated by '#'.
** example: 5#c31bffc137f44faf7efcs4544da827g7ca2cfeaa
**
** muti-authors should be separated by ','. and the user is included in.
** example: october,author0
**
** post order
** order by create time" or "update time"
** 'UPDATED_AT' or 'CREATED_AT'
** order: 'UPDATED_AT'
**
**
** example:
** window.config = {"order":"CREATED_AT","organization":false,"title":"Mirror","user":"LoeiFy","repository":"Recordum","authors":"","perpage":"7","token":"5#c31bffc137f44faf7efcs4544da827g7ca2cfeaa"}
**
*/

window.config = {"order":"CREATED_AT","organization":false,"title":"","user":"","repository":"","authors":"","perpage":"","token":""}
</script>

...
```

Save the `index.html`, push all files to `gh-pages` branch and everything done