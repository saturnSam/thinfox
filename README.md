# thinfox

A minimal three-row userChrome.css for Firefox: tabs, navigation and bookmarks, with the clutter stripped out.

![thinfox screenshot](screenshot.png)

- **Row 1:** tabs and the new tab button
- **Row 2:** back, forward, address bar, downloads, extensions
- **Row 3:** bookmarks toolbar

It also hides the sidebar strip, Firefox View and the tab list button, and tightens the spacing to somewhere between Firefox's normal and compact densities.

## Install

1. Go to `about:config`, search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`.
2. Go to `about:support` and click **Open Folder** next to **Profile Folder**.
3. Create a folder called `chrome` there if there isn't one already.
4. Copy `userChrome.css` into the `chrome` folder.
5. Restart Firefox.

If you already have a `userChrome.css`, paste the contents of this one into it instead of replacing it.

### New tab page (optional)

`userContent.css` turns the new tab page into a single centred column of matching panels:

- **Shortcuts**, which wrap onto another line on narrow windows instead of being hidden
- **Focus timer** and **Checklist** side by side, stacking when there isn't room
- **Recent activity** as a compact list, one line per item

Copy it into the same `chrome` folder, then set up the content it styles:

1. In **Settings → Home → Firefox Home Content**, turn on **Shortcuts** and **Recent activity**, and turn off **Sponsored shortcuts**, **Stories** and **Weather**.
2. On a new tab, click the pencil button in the bottom-right corner and turn on the **Lists** and **Timer** widgets. Any other widgets are hidden by the CSS.
3. Restart Firefox.

The pencil button stays visible, so you can still change wallpaper or widgets.

The panel headings ("Shortcuts", "Focus timer", "Recent activity") are written into the CSS in English. To change them, edit the `content:` values in `userContent.css`.

`userContent.css` is written for Firefox's newer new tab layout. Mozilla changes this page fairly often, so a Firefox update may occasionally need the CSS adjusting.

## Customizing

Hidden toolbar buttons come back while **Customize Toolbar** is open, so you can still rearrange things. To keep a button visible all the time, add its ID to the `:not(...)` list in the nav bar rule.

Tab, button and address bar sizes are set as variables in the `:root` block at the top of `userChrome.css`. Increase them for more room or reduce them for a tighter layout.

On the new tab page, panel width and colours are set as variables at the top of `userContent.css`.

## Uninstall

Delete `userChrome.css` (and `userContent.css` if you used it) from your profile's `chrome` folder and restart Firefox.
