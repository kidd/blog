---
title: org-protocol-github-lines, 14 years later
categories: [emacs]
---

Back in 2012 I wrote
[org-protocol-github-lines](https://github.com/kidd/org-protocol-github-lines):
a userscript that added a button to GitHub PR comments, so clicking it
would open that file and line in Emacs, via `org-protocol`.

GitHub changed its DOM about a million times since then, I moved from
Linux to a Mac, and the thing has been dead for years.

So I opened claude in the repo, and asked it to study the code and the
[original blogpost](http://puntoblogspot.blogspot.com/2012/10/github-emacs-org-protocol-github-lines.html),
and bring it to current date:

- the comment dialogs in PRs should have an extra button, next to
  "cancel" and "comment", that makes emacsclient open that file and line.
- It has to be a tampermonkey script
- it has to be up to date to today's github
- I'm using mac now, so solve how to use org-protocol with mac.

And now it looks like this:

![Open in Emacs next to Cancel](https://raw.githubusercontent.com/kidd/org-protocol-github-lines/master/button.png)

There's also one next to "Resolve comment", so you don't even have to
open the reply box:

![Open in Emacs next to Resolve comment](https://raw.githubusercontent.com/kidd/org-protocol-github-lines/master/resolve-button.png)

# The pieces

- **Browser**: a tampermonkey script. The file path is not in the new
  React diff view as an attribute, but every file has an anchor
  `diff-<sha256 of the path>`, so the script hashes the paths it finds
  in the page until one matches. Hacky, but works.
- **Emacs**: the handler now takes new style org-protocol links
  (`org-protocol://github-lines?repo=user/proj&file=path&line=42`), and
  also looks into `project-known-project-roots` to find your checkout.
- **Mac**: there's no static "this scheme runs that command" config
  like `.desktop` files in Linux. Only an app bundle can own a URL
  scheme. So `os/macos/install.sh` compiles a tiny applescript into
  an app that registers `org-protocol:`. It's not resident: macOS
  launches it on click, it calls `emacsclient -n URL`, and quits.

The setup is in the
[README](https://github.com/kidd/org-protocol-github-lines). Enjoy!


# Extra

> "can you create a blogpost in ~/programmingStuff/blog wrt this update? look at the format of the posts, and the style, and try to replicate it. short and to the point"
