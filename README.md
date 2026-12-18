# Lily Pad Apps website

Public pages for all the Lily Pad apps:

- **Home:** https://lilypadapps.github.io/ (every app, with App Store links; app icons in `icons/`)
- **Privacy policy:** https://lilypadapps.github.io/privacy.html
- **Support:** https://lilypadapps.github.io/support.html

- **Big Pond (2nd and 3rd grade) privacy:** https://lilypadapps.github.io/big-pond/privacy.html
- **Big Pond support:** https://lilypadapps.github.io/big-pond/support.html

The privacy and support URLs are listed in App Store Connect, so keep these paths working. The Big Pond pages are copied from the `lily-pad-math-big-pond` repo, with font paths pointing up one folder.
`privacy.html` and `support.html` are copied from the private `lily-pad-math` repo, so edit them there first.

The web version of the game has been retired. `sw.js` is a cleanup worker that removes the offline copy
from devices that installed it; leave it in place.

Every privacy page here has an "All Lily Pad apps" link back to the home page, top and bottom. That link is only in these site copies: the copies inside the apps leave it out, because children must not reach outside links from the apps.
