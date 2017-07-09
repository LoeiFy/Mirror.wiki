## Install

install via [Node.js](https://nodejs.org)

```bash
$ sudo npm install Mirror -g
```

## Usage

### create new blog

```bash
$ cd blog
$ mirror init
```

or

```bash
$ mirror init blog
```

### configure your blog

**first get your token**

modify `config.yml`

```yml
# site title
title:

# github user: your github username
user:

# issue repository: your issues repository, the issues is the blog content
repository:

# multi-authors, the user name above is included in
# multi-authors must be separated by ',' 
# example: author0,author1
authors:

# token
# token must be separated by '#'
# if your token is 5c31bffc137f44faf7efc4a84da827g7ca2cfeaa 
# the token value is 5#c31bffc137f44faf7efc4a84da827g7ca2cfeaa
token:

# posts per page
perpage: 10
```

### build your blog

```bash
$ mirror build
```

### pulish your blog

just push all files to `gh-pages` branch, and you can also add the domain in `CNAME`