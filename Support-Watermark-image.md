Stories that are shared on social media can have watermark on the hero image

Watermarks are configured in Bold Editor, each section can have a watermark image associated with it, if not , global watermark will be picked for that story.

`storyApi` response gives watermark object which has `social > image-s3key`

By default, the watermark is enabled for all the stories, and we can disable the watermark of a particular story through Bold

Need to update the `imageUrl` under SEO Image tags (by overlaying watermark at the bottom of hero image of the story ) based on toggles (`enableTwitterCards` and `enableOgTags`) under `seoConfig` in `app.js` file of your app.

This updates `og:image` metatag of the story page