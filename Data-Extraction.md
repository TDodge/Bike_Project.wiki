This section walks through the process of finding the URL that contains the data we are looking for, locating the data elements in the web response and extracting these desired data elements.

## Starting URL

**Steps**

1) Type the following into google search bar: "ebay bikes"

2) Select the first link in the search results, which goes to the following URL: https://www.ebay.com/b/Bikes/177831/bn_1865335. This URL is the homepage for bikes sold on eBay

3) On the left hand side of the bike homepage, there are various category filters such as, "Bike Type", "Wheel Size", "Suspension Type", etc... 

   Scroll down until you find "Brand". Click into "Brand" and select "Trek"

4) Once you have selected the "Brand" -> "Trek" filter, you will be taken to the following URL: https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928

5) This URL provides a collection of all items labeled as "Bikes" and where the "Brand" = "Trek". 

   *For reference - as of 9/21/20, this page contained 974 items

## Locating Data Elements

Initially, we will need to extract the following attributes for each item listed on the Trek results page (https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928):

* **_Item Title_** - provides a text description of the item
* **_Item Price_** - provides the current price of the item
* **_Item Link_** - is important because it directs to a product page with more specific details related to each individual item that we may want to extract later
* **_Results Page URL_** - will be tracked for additional context and troubleshooting as we progress through the process. For example, it may be useful to understand the number of items extracted on each results page or to see the last results page we were able to capture while handling pagination before the scraping process broke

## Extracting Data Elements

For this portion of the web scrape process, the following tools will be utilized:

* _Google Chrome - Inspect Elements_
* _SelectorGadget Chrome Plug-in_ : https://chrome.google.com/webstore/detail/selectorgadget/mhjhnkcfbdhnjickkkdbjoemdmbfginb?hl=en
* _Scrapy Python Library_ - Specifically the scrapy shell for this identification portion

**Steps**

1. Use SelectorGadget plug-in to find the tag that contains all item details. Clicking on the item tile on the results page yields `.s-item` in the SelectorGadget dialog box

2. Use Google Chrome -> Inspect -> Elements to confirm that the `li.s-item` tag contains the item information

3. Use Google Chrome -> Inspect -> Elements to find corresponding CSS selectors for "Item Title" = `h3.s-item__title` and "Item Price" = `span.s-item__price`

4. Finding the unique product page URL requires some searching in the Chrome -> Inspect -> Elements window. After some investigation it is discovered that "Item URL" = `a.s-item__link`

5. Now that we have identified the location of the data elements we want to extract from the web response, the next step is to run a test in the Scrapy Shell interface to confirm that the CSS selectors extract the correct data before we create our script. (Download Scrapy here: https://scrapy.org/download/)

6. Type the below code into the Terminal and then Scrapy shell to confirm the correct data attributes are being extracted from the web response:

Terminal:
~~~
scrapy shell "https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928"
~~~

Scrapy Shell:
~~~ python
all_listings = response.css('li.s-item')`
~~~

~~~python
for listing in all_listings:
    title = listing.css('h3.s-item__title::text').extract()
    price = listing.css('span.s-item__price').extract()
    link = listing.css('a.s-item__link::attr(href)').re('^h\S+/[0-9]+\?')
~~~

7. The response from the Scrapy shell confirms that the CSS selectors above are extracting the correct data elements. The next step is now to write a program in Scrapy that systematically extracts these data elements from all listings on the results page.


