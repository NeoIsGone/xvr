# xvr portfolio

One static file (index.html). No build step, no API keys.

## One-time Cloudinary setup
Settings > Security > under "Restricted media types", UNCHECK "Resource list". Save.

## Adding a shoot (every time)
1. Upload the photos/videos for that shoot to Cloudinary and give ALL of them the same tag,
   e.g. `sj-sharks-dec-2026` (lowercase, no spaces). Bulk-tag in the Media Library: select all > Tag.
2. In index.html, add one line at the TOP of the PROJECTS list:
   {tag:"sj-sharks-dec-2026",title:"SJ Sharks game",type:"Event",date:"Dec 2026"},
3. Commit the change on GitHub. Vercel redeploys in about a minute.

Adding more photos to an existing shoot needs no code change: just upload with the same tag
(Cloudinary can take up to an hour to refresh its list).

## Deploy
Put this folder in a GitHub repo, then vercel.com > Add New > Project > import > Deploy.
