THE HERB GARDEN — installable web app
=====================================

Play herb games and grow your own virtual cottage garden. Works offline once opened.

FILES (all at the top level — upload them all together)
  index.html                  the game
  manifest.webmanifest        app name, colours and icons
  sw.js                       service worker (makes it work offline)
  icon-192.png, icon-512.png, icon-maskable-512.png   app icons
  apple-touch-icon.png        iPhone home-screen icon
  *.woff2                     the game's fonts, so it looks right offline
  README.txt                  this file

PUT IT ON GITHUB PAGES
  1. New public repository on github.com (e.g. "herb-garden"), README on.
  2. Add file -> Upload files -> select all the files above (not the folder) -> Commit changes.
  3. Settings -> Pages -> Deploy from a branch -> Branch: main, /(root) -> Save.
  4. After a minute or two it is live at https://YOUR-USERNAME.github.io/herb-garden/

INSTALL
  iPhone (Safari): Share -> Add to Home Screen.
  Android (Chrome): tap Install on the banner, or menu -> Install app.

UPDATING
  Upload the changed files (same names), then open sw.js, change VERSION
  (e.g. 'v1' to 'v2') and upload sw.js too, so installed copies pick up the change.

Progress (the garden, flowers and the wrapped present) is saved on each device.
To re-wrap the present before giving it, tap "Wrap the present up again" at the bottom of the page.
