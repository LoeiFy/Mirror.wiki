## Install

Install via [Node.js](https://nodejs.org), not installed Node.js ? go [here](https://github.com/LoeiFy/Mirror/wiki/Download)

```bash
# it is `Mirror`, not `mirror`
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

Get your [token](https://github.com/LoeiFy/Mirror/wiki/Token) first, and modify `config.yml`

```yml
# organization repository (?)
organization: false

# post order
# order by create time" or "update time"
# 'UPDATED_AT' or 'CREATED_AT'
order: 'UPDATED_AT'

# site title
title:

# user name or organization name
user:

# issue repository: your issues repository, the issues is the blog content
# set 'organization' to true, if it is a organization repository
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

An example of the [config](https://github.com/LoeiFy/Mirror/wiki/Config-example)

### build your blog

```bash
$ mirror build
```

### pulish your blog

just push all files to `gh-pages` branch, and you can also add the domain in `CNAME`

## Example

The Site: https://mirror.am0200.com/

The Site Repo: https://github.com/LoeiFy/Mirror/tree/gh-pages

The Site Content: https://github.com/LoeiFy/Recordum/issues