# gh-lspr
`gh lspr` is GitHub CLI extension. It helps you to check pull requests which you need to respond.

![Show pull request list](./demo.gif)

## Installation
You need to install [GitHub CLI](https://github.com/cli/cli#installation) before you can use this extension.

```shell
$ gh extension install kentaro-m/gh-lspr
```

## Usage
- `gh lspr`
  - Show separate lists for review requests, review involvement, reviews you've submitted, mentions, and pull requests you've created
  - Pull requests that match the review requests or submitted reviews filters are excluded from the review involvement list
- `gh lspr --state open`
  - Show only open pull requests
- `gh lspr --state closed`
  - Show only closed pull requests
- `gh lspr --state merged`
  - Show only merged pull requests
- `gh lspr --state all`
  - Show pull requests regardless of state
- `gh lspr --review-requested` ( `gh lspr -rr` )
  - Show pull request list which filter by review requested to others
- `gh lspr --review-involves`
  - Show pull requests where you or your team were asked to review, including pull requests you or a teammate have already reviewed
- `gh lspr --reviewed` ( `gh lspr -r` )
  - Show pull request list which filter by reviewed by me
- `gh lspr --created` ( `gh lspr -c` )
  - Show pull request list which filter by created by myself
- `gh lspr --mentioned` ( `gh lspr -m` )
  - Show pull request list which filter by mentioned to others

### Options
- `-o`, `--org`
  - Filter by organization name or user name
- `-s`, `--state`
  - Filter by pull request state: `open`, `closed`, `merged`, or `all` (default `open`)
- `-l`, `--limit`
  - Maximum number of items to fetch (default 10)
- `-h`, `--help`
  - Show help

## Licence
MIT
