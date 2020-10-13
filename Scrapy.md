After determining the data elements we need and how to successfully extract them from the web response, the next step is to build a python program that systematically executes this task using the Python library Scrapy. 

*For more information on Scrapy, see the Scrapy documentation https://docs.scrapy.org/en/latest/index.html and tutorial https://docs.scrapy.org/en/latest/index.html

## New Project

* To start a new Scrapy project - open Terminal and navigate to the directory where you want to store the Scrapy project. For this project, the location is: `/Users/thomasdodge/Desktop/PythonProjects/BikeProject`. Once in the desired directory, execute the below command to create a new Scrapy project:

   `scrapy startproject eBayScrapy2`

* Once the above command is executed in terminal, go to `Sublime Text -> Project -> Open Project` and navigate to the location of the new Scrapy folder created above. You should now see a directory called `eBayScrapy2` which contains pre-populated folders and files. We will describe the purpose of each as we go through the process of building our Scrapy program.

## Spider

* The portion of the Scrapy program that makes a web request and parses the response is called the spider. After completing the previous step of generating a new Scrapy project, you will see an auto-generated folder named "spiders". This is where we will store the files that will execute data extraction. 

* Create a file named `ebay_spider2.py` and save it in the spiders directory. Confirm file is in the right location by viewing project directory in Sublime Text and paste in the below:

**ebay_spider2.py**
~~~ python
import scrapy

class eBaySpider2(scrapy.Spider):
	name = 'ebay2'

	start_urls = ['https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928']

	def parse(self, response):

		all_listings = response.css('li.s-item')

		for listing in all_listings:	
			yield {
			'title': listing.css('h3.s-item__title::text').extract(),
			'price': listing.css('span.s-item__price::text').extract(),
			'link': listing.css('a.s-item__link::attr(href)').re('^h\S+/[0-9]+\?'),
			'page': response.request.url
			}
~~~


> Each spider must have a unique `name` attribute. Here we use 'ebay2'

> `start_urls` takes a list of URLs to create the request. The value above was taken from our previous work of finding correct URL

> `parse()` is a scrapy method that will be called to handle the response downloaded for each of the requests made

> The contents of the `parse()` method above is a result of our previous work in determining which data elements to extract and the CSS selectors that yield the data we are looking for

* To verify the above spider is functioning correctly, navigate to the 'spiders' directory in Terminal and run the following: `scrapy crawl ebay2`. The result should look something like: 

`{'title': ['Cannondale Flash 29er Lefty Mountain Bike Trek Bicycle Large'], 'price': ['$2,300.00'], 'link': ['https://www.ebay.com/itm/Cannondale-Flash-29er-Lefty-Mountain-Bike-Trek-Bicycle-Large/284018132225?'], 'page': 'https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928'}`

## Items & Pipelines

Once the previous step is confirmed, we know that we are able to successfully extract the desired data from the web response. If this was a one-time task, you could simply export the data to a json file using the following command: `scrapy crawl ebay2 -o ebay2.json` 

For our purposes, we are looking to build a data extraction pipeline that stores the data from the web response into a database. To accomplish this, we need to utilize the auto-generated `items.py` & `pipelines.py` files in our scrapy directory.

**Items**

The first step in creating the pipeline is to define each "item" - data element that was extracted by the spider from the web response - in the `items.py` file.

**items.py**
~~~ python
import scrapy

class Ebayscrapy2Item(scrapy.Item):
    title = scrapy.Field()
    price = scrapy.Field()
    link = scrapy.Field()
    page = scrapy.Field()
~~~

Now we need to update our `ebay_spider2.py` spider file to interact with our item class and convert the data we extracted to Scrapy items. This will enable us to send these items to a database in the next step. 

**ebay_spider2.py**
~~~ python
import scrapy
from eBayScrapy2.items import Ebayscrapy2Item

class eBaySpider2(scrapy.Spider):
	name = 'ebay2'

	start_urls = ['https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928']

	def parse(self, response):

		items = Ebayscrapy2Item()

		all_listings = response.css('li.s-item')

		for listing in all_listings:	

			items['title'] = listing.css('h3.s-item__title::text').extract()
			items['price'] = listing.css('span.s-item__price::text').extract()
			items['link'] = listing.css('a.s-item__link::attr(href)').re('^h\S+/[0-9]+\?')
			items['page'] = response.request.url

			yield items
~~~


**Pipelines**

With the items we are extracting defined, we now need to edit our `pipelines.py` file to specify where we want to store these items after they are extracted by our spider. However, we first need to introduce **SQLite**, which is the relational database system we will be using to store our data. 

> SQLite is the ideal solution for v1 of this build because we can save our database locally on our own machine as a .sqlite file. We can then view the tables of our database and run SQL commands in the free DB Browser for SQLite application: https://sqlitebrowser.org/. 

To create a new database to send our extracted data to, we simply need to click on the 'New Database' icon within the DB Browser application. Our new database is saved in the following path: `/Users/thomasdodge/Desktop/PythonProjects/BikeProject/SQL/ebay2.db` After creating a database file to store our tables in, we now need to create functions in the `pipelines.py` that ingest our extracted data items, connect to our SQLite DB, create a new table in SQLite and store our items in that newly created table. The code below accomplishes these objectives:

**pipelines.py**
~~~ python
import sqlite3
import datetime

class Ebayscrapy2Pipeline(object):

	def __init__(self):
		self.create_connection()
		self.create_table()

	def create_connection(self):
		self.conn = sqlite3.connect('/Users/thomasdodge/Desktop/PythonProjects/BikeProject/SQL/ebay2.sqlite')
		self.cur = self.conn.cursor()

	def create_table(self):
		self.cur.execute("""DROP TABLE IF EXISTS daily_listings_20200930""")
		self.cur.execute("""CREATE TABLE daily_listings_20200930(scraped_time text, page text, title text, price text, link text)""")

	def process_item(self, item, spider):
		self.store_db(item)

	def store_db(self,item):
		self.cur.execute("""INSERT INTO daily_listings_20200930 values (?,?,?,?,?)""", (datetime.datetime.now(), item['page'], item['title'][0], item['price'][0], item['link'][0]))
		self.conn.commit()
~~~

Now that our `pipelines.py` file is updated, we need to go into the `settings.py` file and un-comment the pipelines section:

~~~ python
# Configure item pipelines
# See https://docs.scrapy.org/en/latest/topics/item-pipeline.html
ITEM_PIPELINES = {
   'eBayScrapy2.pipelines.Ebayscrapy2Pipeline': 300,
}
~~~

With our `items.py` , `pipelines.py`, `ebay_spider2.py` & `settings.py` files updated, running `scrapy crawl ebay2` will now yield results in our SQLite Database.

## Pagination

After completing the previous steps, we have successfully built a data pipeline that makes a web request, extracts the desired data elements from the response and stores them in an SQL database for analysis. The only problem is that not all Trek bikes are displayed on the initial results page - there are 900+ results spread across ~20 pages. To account for this pagination, we need our spider to loop through each results page using the pagination links at the bottom.

At the bottom of `https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928` there is a "next page" icon that contains an URL value for the next page. Using Chrome Developer Tools + Scrapy Shell, we can extract this value the same way we did for the data elements related to each item (bike). To follow these "next page" URL links, see the below section at the bottom of the `parse()` function in the `ebay_spider2.py` file:

**ebay_spider2.py**
~~~ python
import scrapy
from eBayScrapy2.items import Ebayscrapy2Item
from time import sleep
from random import uniform

class eBaySpider2(scrapy.Spider):
	name = 'ebay2'

	start_urls = ['https://www.ebay.com/b/Trek-Bikes/177831/bn_1966928']

	def parse(self, response):

		items = Ebayscrapy2Item()

		all_listings = response.css('li.s-item')

		for listing in all_listings:	

			items['title'] = listing.css('h3.s-item__title::text').extract()
			items['price'] = listing.css('span.s-item__price::text').extract()
			items['link'] = listing.css('a.s-item__link::attr(href)').re('^h\S+/[0-9]+\?')
			items['page'] = response.request.url

			yield items

##
		next_page = response.css('a.ebayui-pagination__control[rel="next"]::attr(href)').extract_first()
		print(next_page)

		if next_page is not None:
			sleep(uniform(3,6))
			yield response.follow(next_page, callback=self.parse)
~~~


> **Note on bot restrictions and friendly scraping**: When first attempting this pagination section, the above code was only returning the first 4 pages and stopping on #5, despite being ~20 total pages to loop through. After some investigation (testing in Scrapy shell + Chrome Developer view inspection + testing in browser), it was discovered that the google bot user_agent value manually inserted into the settings.py file was causing results to be restricted. I switched the value to my actual user_agent ('Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_6) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/85.0.4183.121 Safari/537.36') and inserted the sleep() functionality to mimic human browsing, and the program was able to extract data from all of the results pages. 


Next Steps:
- Automating this program to run daily in MS Azure & AWS
- DB schema : master table that ingests data from dailylistings pulls and handles dupes and tracking first_appeared and last_appeared
- Email triggered when certain conditions met
- Visualizations on top of tables in MS Azure & AWS