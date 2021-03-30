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
