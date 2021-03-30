We decided to integrate Ads in our app using React Native, which would maintain the same performance with and without them. 
## How to Enable ?
There is a toggle for enabling ads in BlackKnight. 
### Steps to enable the toggle: 
1. Open BlackKnight. 
2. Click on the config files and check for `ads.yml` file.
3. Search for `enable_ads` key in that file. If key is not present, add it. 
4. Make the value to `true`.
5. And save the file.

Done. Ads are enabled on your site. 

## Choose your way to load the Ads
### Loading Ads Asynchronously - 
If you prefer to maintain the performance for your site than ads loading faster then you need to go with this flow. As the performance doesn't change even with ads as they will not displayed in the initial load. But you will be observing a delay of few secs for the ads to load. 
### Loading Ads Synchronously -  
If you prefer to load your ads faster than the performance for your site then go this flow. The Ads load along with the page. But this will hit your performance. 

We have provided a toggle to load the ads `Asynchronously` or `Synchronously`. You can choose either of them.
### Steps to enable the toggle : 
1. Open BlackKnight. 
2. Click on the config files and check for `ads.yml` file.
3. Search for `load_ads_synchronously` key in that file. If key is not present, add it. 
4. If you prefer to load your ads synchronously, make the value to `true` orelse `false`.
5. And save the file.

Done. 

## Lazy Loading
Lazy loading enables pages to load faster, reduces resource consumption and contention, and improves view-ability rate by pausing the requesting and rendering of ads until they approach the user's viewport.

### Sample code : 
```
        googletag.pubads().enableLazyLoad({
          fetchMarginPercent: 500, ( Fetch slots within 5 viewports )
          renderMarginPercent: 200, ( Render slots within 2 viewports )
          mobileScaling: 2.0 ( Double the above values on mobile, where viewports are smaller and users tend to scroll faster )
        });
```
The values for the above parameters `fetchMarginPercent`, `renderMarginPercent` and `mobileScaling` can be changed. By default, the values are `0`. 
There is a toggle for lazy loading ads. If you prefer to enable this feature, follow the below steps. 
### Steps to change/add the parameter values: 
1. Open BlackKnight. 
2. Click on the config files and check for `ads.yml` file.
3. Search for `enable_lazy_load_ads` and the parameters in that file. If not available, add them. 
4. Make this `enable_lazy_load_ads` key's value to `true` and add preferred values to the parameters.
5. And save the file. 
 
Done. 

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

After creating the Ads in Ad manager, you need to specify the slots and sizes for your ads to show up on pages in the frontend. 

## Top Ad 
1. This ad shows up at the top of every page. 
Which looks like below on Home page - 

<img width="1200" alt="Screenshot 2021-03-30 at 1 46 25 PM" src="https://user-images.githubusercontent.com/18402707/112956814-77ee6e80-915e-11eb-8f79-81eccdf8f639.png">

2. The ad unit name should be added in the BlackKnight config.
3. The size of the ad unit and viewport size mapping values also should be added in BlackKnight config. 

### Steps to add the values : 
1. Open BlackKnight. 
2. Click on the config files and check for `ads.yml` file.
3. Search for `top-ad` in that file. If not available, add it. 
4. Add `adUnit`, `sizes` and `viewPortSizeMapping` parameters inside it and preferred values to the parameters as shown below.

<img width="374" alt="Screenshot 2021-03-30 at 1 54 40 PM" src="https://user-images.githubusercontent.com/18402707/112957866-7e311a80-915f-11eb-90b9-a464023e37d0.png">

  The above ad slot will display different sized ads depending on the size of the 
  browser viewport at page load time.
   *  When viewport is 728x0, ads sized 728x90 may be displayed.
   *  When viewport=0x0, ads sized 320x50 may be displayed.
  
5. Save the file after updating. 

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
   *  When viewport is 728x0, ads sized 728x90 may be displayed.
   *  When viewport=0x0, ads sized 300x250 may be displayed.
  
5. Save the file after updating. 
## Best Practices
We have followed all the best practices mentioned in [here](https://developers.google.com/publisher-tag/guides/ad-best-practices)