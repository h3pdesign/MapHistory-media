# MapHistory-media

The relief pictures and the music of [MapHistory](https://github.com/h3pdesign/MapHistory), published as a website of their own, because GitHub Pages allows 1 GB for each website. MapHistory loads them from here.

This repository holds only the workflow. The files come from `public/earth` and `public/music` of MapHistory, so change them there. The workflow looks for changes every 30 minutes. To publish at once, run **Publish media** under Actions.

GitHub switches the schedule off after 60 days without a commit in this repository. MapHistory keeps working then, but new pictures and pieces take space on the main website again until someone runs the workflow or switches it on.

Sources and licences of all files are listed in [MapHistory](https://github.com/h3pdesign/MapHistory#sources-and-licences).
