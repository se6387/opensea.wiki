To run the program, first make sure Python is installed in the user’s system. Python can be installed from this link:

https://www.python.org/downloads/

	To allow the system to function, Scrapy must be installed in the system or virtual environment the user is <br>
employing to run the scrapers. To install Scrapy in your system, type the following into the user’s command line:

pip install scrapy

Unpack the project folder, then cd to opensea/openseadetail. To parse a details page, run the following command line in the openseadetail folder of the program:

scrapy crawl openseacollectionspider

To parse a transactions page, run the following line in the main program folder:

scrapy crawl etherscanspider
