Story templates are now integrated with Arrow Styles:

 * Once the story is fetched, based  on story-template we can switch to the Text / Video / Photo / Listicle / Blog template. 
* We can also pass  common Template Configuration (like: related stories, slots, publisher details and other props) for all Story Templates in 
  Wrapper component itself or we can pass different configuration inside the individual Text / Photo / ... component(s).  

  Please check the following snippet 
 
``` 
       import React, { useState, useEffect } from "react";
       import { loadRelatedStories } from "../../../api/utils";
       import { TextStory, LiveBlogStory, ListicleStory, PhotoStory, VideoStory } from "./index";
       import { AdPlaceholder } from "../../arrow/components/Atoms/AdPlaceholder";
 
    function StoryWrapper({ story, config }) {
       const [relatedStories, setRelatedStories] = useState([]);
       const storyTemplate = story["story-template"];
       const templateConfig = {
         asideCollection: {
           data: relatedStories,
           slotData: [
              {
                type: "ad",
              },
              {
                type: "collection",
              },
              {
                type: "ad",
              },
            ],
            config: {
              collectionNameBorderColor: "#3a9fdd",
              title: "Aside Collection Title",
              showAuthor: true,
              showTime: true,
              showReadTime: true,
              showSection: true,
            },
           },
           templateType: "default",
           showSection: true,
           publishedDetails: {
             enablePublishedTime: true,
             enableUpdatedTime: true,
             showReadTime: true,
           },
        }
       .....
       ......

      useEffect(() => {
         loadRelatedStories(story, config).then((relatedStories) => setRelatedStories(relatedStories));
       }, []);

      switch (storyTemplate) {
        case "text":
           return (
             <TextStory
                story={story}
                config={{ ...config, ...templateConfig }}
                adWidget={adWidget}
                adPlaceholder={<AdPlaceholder height="250px" width="300px" />}
             />
          );
       case "video":  ....;
       
       case "photo":  ....;
      
       case "listicle": ....;
      
       case "live-blog": ....;
      
        default: ....;
     
       }
     }
    ....
    ....
   export default React.memo(StoryWrapper);
```
* Add the loadRelatedStories function under **utils** folder

```
export const loadRelatedStories = async (story, config) => {
  const { mountAt } = config || {};
  const mountAtPrefix = mountAt || "";
  const sectionQuery = story.sections && story.sections.length !== 0 ? `section-id=${story.sections[0].id}` : "";
  const response = await global
    .wretch(`${mountAtPrefix}/api/v1/stories/${story.id}/related-stories?${sectionQuery}`)
    .query({
      fields: STORY_FIELDS,
    })
    .get()
    .json((relatedStories) => relatedStories["related-stories"]);
  return response;
};
```