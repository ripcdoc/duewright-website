# Duewright website

The public website for [Duewright Billpay](https://github.com/ripcdoc/duewright-billpay), a free, open-source bill planner that you run yourself. It is live at <https://duewright.nobull-it.com>.

It is plain HTML with pictures and one video. There is nothing to build, no scripts, no trackers, and nothing is loaded from other companies.

## What is where

- `site/` is the website. Only the files in this folder are published. `site/index.html` is the whole page.
- Everything outside `site/`, such as this file, stays on GitHub and is never put on the web server.

## Look at it on your own computer

Download the repository and open `site/index.html` in a browser.

## Change it

1. Make the change on a branch, inside `site/`, and open a pull request.
2. The owner reviews and merges it into `main`.
3. The owner runs one command on the web server. It fetches `main` and publishes `site/`. Merging alone does not change the live site.

To undo a change, revert its pull request and publish again.

This repository is public. Keep passwords, server names, addresses, folders and usernames out of it, and use only invented bills and amounts in pictures.

The Duewright name, logo and Dewey Hoot are covered by [their own terms](https://github.com/ripcdoc/duewright-billpay/blob/main/assets/brand/LICENSE.md). The Fraunces font keeps its license in `site/img/fraunces-license.txt`.
