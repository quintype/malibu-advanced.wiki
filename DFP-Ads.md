We decided to integrate Ads in our app using Vanilla JavaScript.
## How to Enable ?
There is a toggle for enabling ads in BlackKnight. 
### Steps to enable the toggle: 
1. Open BlackKnight. 
2. Click on the config files and create `/app/config/ads.yml` file.
3. Add the following key and respective values.


Key | Value | Description
--- | --- | ---
dfp_ads | object | Contain keys related to ads
enable_ads | boolean | Toggle for enabling ads on the site
load_ads_synchronously  | boolean | Toggle for loading ads synchronously or asynchronously on the site 
enable_lazy_load_ads | boolean | Toggle for enabling lazy loading the ads on the site
fetch_margin_percent | number | It fetches slots within specified viewports
render_margin_percent | number |  It renders slots within specified viewports
mobile_scaling | number | It multiplies the specified value with the above values for mobile
network_id | number | DFP network id
slots | object |  Contain all the ad units required for the site

Sample `/app/config/ads.yml` config file - 
```
dfp_ads:
  load_ads_synchronously: false
  enable_ads: true
  enable_lazy_load_ads: true
  fetch_margin_percent: 0
  render_margin_percent: 0
  mobile_scaling: 0
network_id: "<-dfp network id->"
slots:
  top_ad:
    ad_unit: "/<-dfp network id->/<-inventory name->"
    sizes: [[728, 90], [320, 50]]
    view_port_size_mapping:
      - viewport: [728, 0]
        sizes: [[728, 90]]
      - viewport: [0, 0]
        sizes: [[320, 50]]
  listing_page_ads:
    ad_unit: "/<-dfp network id->/<-inventory name->"
    sizes: [[728, 90], [300, 250]]
    view_port_size_mapping:
      - viewport: [728, 0]
        sizes: [[728, 90]]
      - viewport: [0, 0]
        sizes: [[300, 250]]
  story_page_ads:
    ad_unit: "/<-dfp network id->/<-inventory name->"
    sizes: [[728, 90], [300, 250]]
    view_port_size_mapping:
      - viewport: [728, 0]
        sizes: [[728, 90]]
      - viewport: [0, 0]
        sizes: [[300, 250]]
```

### If `load_ads_synchronously` is false
Will be loading the script related to ads on the frontend with a delay of few seconds. Here, the ads will not be loaded on initial page load hence there will be no impact on page performance.

### If `load_ads_synchronously` is true
Will be loading the script related to ads on the initial page render and this will impact the page performance.


## Lazy Loading
Lazy loading enables pages to load faster, reduces resource consumption and contention, and improves view-ability rate by pausing the requesting and rendering of ads until they approach the user's viewport.

### Sample code : 
```
        googletag.pubads().enableLazyLoad({
          fetchMarginPercent: fetch_margin_percent , ( If fetch_margin_percent is 500, fetch slots within 5 viewports )
          renderMarginPercent: render_margin_percent, ( If render_margin_percent is 200, render slots within 2 viewports )
          mobileScaling: mobile_scaling ( If mobile_scaling is 2.0, it doubles the above values on mobile, where viewports are smaller and users tend to scroll faster )
        });
```
The values for the above parameters `fetch_margin_percent`, `render_margin_percent` and `mobile_scaling`, by default is `0`. 


## How to create Ads on Ad manager ?

### Terms

**Network** - Company representing multiple advertisers and agencies.

**Advertiser** - Advertising organisation purchasing your site inventory.

**Ad serving** - The process by which DFP chooses the best ads to serve to an ad request, and then returns the corresponding creative code

**Ad tag** - HTML tags or JavaScript code generated and then included in the webpage or app source where the ads should be displayed.

**Ad unit** - Discrete spaces on your site for ads. You can define an ad unit on your site with a name, description, and dimensions.

**Company** - An advertiser, agency, or organisation that buys ad space and supplies the creatives for line items. Each order is associated with a company, and you can invite company contacts to view reports about their campaigns.

**Creative** - A code snippet, file or link that generates an ad. (The terms creative and ad may be used interchangeably.) DFP supports a variety of creative types, including Third party, Image, DoubleClick tag, and DoubleClick Rich Media.

**Creative assignment** - Type of assignment used to specify characteristics of how the creative is served, such as the click-through URL, the position of the creative in a sequential rotation, and so on.

**Creative association** - The assignment of one or more creatives to a line item.

**Creative rotation** - The technique by which multiple creatives assigned to a line item are displayed, either evenly, weighted, sequential, or optimised.

**Line item** - An advertiser's commitment to purchase a specific number of ad impressions (CPM), user clicks (CPC), or time (CPD), on certain dates at a specified price. A line item specifies where an advertiser's ads will appear, and may specify when an ad may be shown. 

**Order/Campaigns** - An agreement between an interactive advertising seller and a buyer that specifies the details of an advertising campaign. Orders contain one or more line items.

Explain about creating creatives, line items, ad units etc. (Sanjeev fill this up with screenshots)


## Slots 

This object contains ad units with respective sizes.

```
slots:
  top_ad:
    ad_unit: "/<-dfp network id->/<-inventory name->"
    sizes: [[728, 90], [320, 50]]
    view_port_size_mapping:
      - viewport: [728, 0]
        sizes: [[728, 90]]
      - viewport: [0, 0]
        sizes: [[320, 50]]

```
In the above sample config,
 * `top_ad` is the key required to get the ad config related to top ad. 
 *  `sizes` key is the inventory's respective sizes.
 *  `view_port_size_mapping` key is used to map the ad unit based on viewport. In the above sample config of `top_ad`, ad unit of size 728x90 is served on viewport above 728 pixels and ad unit of size 320x50 is served on viewport between 0 pixels to 728.

## Top Ad (top_ad )
1. This ad shows up at the top of every page. 
Which looks like below on Home page - 

<img width="1200" alt="Screenshot 2021-03-30 at 1 46 25 PM" src="https://user-images.githubusercontent.com/18402707/112956814-77ee6e80-915e-11eb-8f79-81eccdf8f639.png">

  
## Listing Page Ads
1. These Ads will be displayed after each collection on all listing pages. 

<img width="674" alt="Screenshot 2021-03-30 at 4 42 37 PM" src="https://user-images.githubusercontent.com/18402707/112980033-fa832800-9176-11eb-9f40-39a30d8c767b.png">

2. The ad unit name should be added in the BlackKnight config.
3. The size of the ad unit and viewport size mapping values also should be added in BlackKnight config. 

### Steps to add the values : 
1. Open BlackKnight. 
2. Click on the config files and check for `ads.yml` file.
3. Search for `listing-page-ads` in that file. If not available, add it. 
4. Add `adUnit`, `sizes` and `viewPortSizeMapping` parameters inside it and preferred values to the parameters as shown below.

<img width="422" alt="Screenshot 2021-03-30 at 4 45 56 PM" src="https://user-images.githubusercontent.com/18402707/112980371-6cf40800-9177-11eb-8654-159be7602526.png">

  The above ad slot will display different sized ads depending on the size of the 
  browser viewport at page load time.
   *  When viewport is 728x0, ads sized 728x90 may be displayed.
   *  When viewport=0x0, ads sized 300x250 may be displayed.
  
5. Save the file after updating. 

## Story Page Ads
1. These Ads will be displayed after each card in a story.

<img width="540" alt="Screenshot 2021-03-30 at 4 50 47 PM" src="https://user-images.githubusercontent.com/18402707/112980923-2226c000-9178-11eb-95e7-df498ba8ec40.png">

2. The ad unit name should be added in the BlackKnight config.
3. The size of the ad unit and viewport size mapping values also should be added in BlackKnight config. 

### Steps to add the values : 
1. Open BlackKnight. 
2. Click on the config files and check for `ads.yml` file.
3. Search for `story-page-ads` in that file. If not available, add it. 
4. Add `adUnit`, `sizes` and `viewPortSizeMapping` parameters inside it and preferred values to the parameters as shown below.

<img width="426" alt="Screenshot 2021-03-30 at 4 52 01 PM" src="https://user-images.githubusercontent.com/18402707/112981051-471b3300-9178-11eb-90d8-51fcef47db6a.png">

  The above ad slot will display different sized ads depending on the size of the 
  browser viewport at page load time.
   *  When viewport is 728x0, ads sized 728x90 will be displayed.
   *  When viewport=0x0, ads sized 300x250 will be displayed.
  
5. Save the file after updating. 