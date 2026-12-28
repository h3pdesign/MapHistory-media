# MapHistory-media

The largest files of [Orbiseum](https://github.com/h3pdesign/Orbiseum), published as a website of their own, because GitHub Pages allows 1 GB for each website. Orbiseum loads them from here.

This repository holds only the workflow. The files come from `public/` of Orbiseum, so change them there: relief, music, art, battles, castles, the Moon, research terrain, expeditions, portraits and city plans. To move another folder here, add it to `movable` in `src/files.js` of Orbiseum and to both lists in the workflow. The workflow looks for changes every 30 minutes and takes the version that the main website published last. To publish at once, run **Publish media** under Actions.

GitHub switches the schedule off after 60 days without a commit in this repository. Orbiseum keeps working then, but new pictures and pieces take space on the main website again until someone runs the workflow or switches it on.

Sources and licences of all files are listed in [Orbiseum](https://github.com/h3pdesign/Orbiseum#sources-and-licences).
