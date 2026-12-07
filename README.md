# gh-screenshot

A [GitHub CLI](https://cli.github.com) extension that adds screenshots to a pull request from the terminal,
without a browser.

`gh` has no way to upload images to a pull request: the upload behind the comment box only works with a
browser session. That is awkward for scripts, CI jobs and coding agents, and for private repositories you
cannot host the image somewhere else. `gh screenshot` stores the images in the repository itself, out of
sight, and links them in the pull request body.

```bash
gh screenshot 58 --write --alt "Settings page" settings.png
```

## Install

```bash
gh extension install awatertrevi/gh-screenshot
```

Requires Python 3.7 or newer and a `gh` login that may push to the repository. No other dependencies.

## Usage

```
gh screenshot <pr> [-R owner/repo] [--write] [--alt text] file...
gh screenshot <pr> [-R owner/repo] --list
gh screenshot <pr> [-R owner/repo] --delete
```

| Option | What it does |
| --- | --- |
| *(none)* | Uploads the files and prints one Markdown image line per file. |
| `--write` | Replaces the content under the `## Screenshots` heading of the pull request body with the images. Appends the heading when the body has none. |
| `--alt text` | Alt text for a file. Repeat it once per file, in the same order. Defaults to the file name. |
| `-R owner/repo` | The repository of the pull request. Defaults to the repository of the current directory. |
| `--list` | Prints the URLs of the images stored for this pull request. |
| `--delete` | Deletes the stored images of this pull request. |

Accepted formats: png, jpg, gif and webp, up to 25 MB per file.

## How it works

The files are committed through the Git Data API (blob, tree, commit) and the commit is put under the ref
`refs/screenshots/pr-<number>` in the pull request's repository. The pull request links to
`https://github.com/<owner>/<repo>/blob/<commit>/<file>?raw=true`.

- The ref is neither a branch nor a tag. It does not show up in the branch list, does not trigger workflows
  and is not fetched by a normal `git clone` or `git fetch`.
- A second upload for the same pull request creates a new commit on top of the previous one, so links from
  the first upload keep working.
- A file with the same name as an earlier one gets a suffix (`home-2.png`).

## Good to know

- **Who can see the images:** everyone who can read the repository, and nobody else. In a private
  repository GitHub serves them only to signed-in users with access.
- **Email notifications** do not show the images, because the mail client has no GitHub session.
- **Repository size:** the images are objects in the repository. They are not part of a normal clone, but
  they do count towards the repository's size on GitHub until you run `--delete`.
- **After `--delete`** the links in the pull request stop working once GitHub cleans up the unreferenced
  commit. Delete only when the pull request no longer needs the images.
- **Pull requests from a fork:** the images go into the base repository, so you need push access there.
- `--write` replaces everything under `## Screenshots`, including text you put there by hand.

## License

[MIT](LICENSE)
