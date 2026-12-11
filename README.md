# How to Scrape Google Search Results: Python Tutorial

[![Oxylabs promo code](https://github.com/oxylabs/scrape-google-python/blob/main/21-Google-Scraper-API.png)](https://oxylabs.io/products/web-api/scrape/serp/google?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

In this tutorial, we showcase how to scrape public Google data with Python and Oxylabs’ [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877), which requires a subscription. To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

  * [What is a Google SERP?](#what-is-a-google-serp)
  * [Is it legal to scrape Google results?](#is-it-legal-to-scrape-google-results)
  * [Scraping public Google data with Python and Oxylabs Scraper API](#scraping-public-google-data-with-python-and-oxylabs-scraper-api)
  * [Set up a payload and send a POST request](#set-up-a-payload-and-send-a-post-request)
    + [Customizing query parameters](#customizing-query-parameters)
    + [Basic parameters](#basic-parameters)
  * [Location query parameters](#location-query-parameters)
    + [Controlling the number of results](#controlling-the-number-of-results)
    + [Python code for scraping Google search data](#python-code-for-scraping-google-search-data)
    + [Export scraped data to a CSV](#export-scraped-data-to-a-csv)
    + [Handling errors and exceptions](#handling-errors-and-exceptions)
  * [Practical use cases](#practical-use-cases)
  * [Why choose Oxylabs?](#why-choose-oxylabs)
  * [FAQ](#faq)
  * [Learn more](#learn-more)
  * [Contacts](#contacts)

## What is a Google SERP? 

Upon any discussion of scraping Google search results, you’ll likely run into the “SERP” abbreviation. SERP stands for Search Engine Results Page; it’s the page you get after entering a query into the search bar. SERPs contain various features and elements, such as:

1. Featured snippets
2. Paid ads
3. Video carousel
4. People also ask
5. Local pack
6. Related searches

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877) instead.

## Is it legal to scrape Google results? 
The legality of scraping Google search data is largely discussed in the scraping field. As a matter of fact, scraping publicly available data on the internet – including Google SERP data – is legal. However, it may vary from one situation to another, so it’s best to seek legal advice about your specific case. 

## Scraping public Google data with Python and Oxylabs Scraper API 

1. Install required Python libraries
To follow this guide on scraping Google search results, you’ll need the following: 

- Credentials for Oxylabs' [SERP Scraper API](https://oxylabs.io/products/web-api/scrape/serp?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877) – register on the [dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877);
- Python;
- Requests library.

First, sign up for Oxylabs' Google Search Results API and save your `username` and `password`. 

Then, download and install Python 3.8 or above from the [python.org](https://www.python.org/) website. Finally, install the [Request library](https://pypi.org/project/requests/) by using the following command: 

`$python3 -m pip install requests`

If you’re using Windows, choose Python instead of Python3. The rest of the command remains the same: 

`d:\amazon>python -m pip install requests`

## Set up a payload and send a POST request

Create a new file and enter the following code:

```
import requests
from pprint import pprint

payload = {
    'source': 'google',
    'url': 'https://www.google.com/search?hl=en&q=newton'  # search for newton
}

response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('USERNAME', 'PASSWORD'),
    json=payload,
)

pprint(response.json())
```

Here’s what the result should look like:

```
{
    "results": [
        {
            "content": "<!doctype html><html>...</html>",
            "created_at": "YYYY-DD-MM HH:MM:SS",
            "updated_at": "YYYY-DD-MM HH:MM:SS",
            "page": 1,
            "url": "https://www.google.com/search?hl=en&q=newton",
            "job_id": "1234567890123456789",
            "status_code": 200
        }
    ]
}
```

Notice how the `url` in the payload dictionary is a Google search results page. In this example, the keyword is `newton`.

As you can see, the query is executed and the page result in HTML is returned in the content key of the response.

### Customizing query parameters
Let's review the payload dictionary from the above example for scraping Google search data.

```
payload = {
    'source': 'google',
    'url': 'https://www.google.com/search?hl=en&q=newton'
}
```

The dictionary keys are parameters used to inform Google Scraper API about required customization. 

The first parameter is the `source`, which is really important because it sets the scraper we’re going to use. 

The default value is `Google` – when you use it, you can set the url as any Google search page, and all the other parameters will be extracted from the URL. 

Although in this guide we’ll be using the `google_search` parameter, there's many others: `google_ads`, `google_travel_hotels`, `google_lens`, and more (full list [here](https://developers.oxylabs.io/api-targets/search-engines/google?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877).
 
Keep in mind that if you set the source as `google_search`, you cannot use the `url` parameter. Luckily, you can use several different parameters for acquiring public Google SERP data without having to create multiple URLs (more on that in the next paragraph.) 

### Basic parameters
We’ll build the payload by adding the parameters one by one. First, begin with setting the source as `google_search`.

```
payload = {
    'source': 'google_search',
}
```

Now, let’s add `query` – a crucial parameter that determines what search results you’ll be retrieving. In our example, we’ll use `newton` as our search query. At this stage, the payload dictionary looks like this:

```
payload = {
    'source': 'google_search',
    'query': 'newton',
}
```

That said, `google_search` and query are the two essential parameters for scraping public Google search data. If you want the API to return Google search results at this stage, you can use `payload`. Now, let’s move to the next parameter. 

## Location query parameters
If you want to see the results from Germany, use the `geo_location` parameter— `'geo_location':'Germany'`. See the [documentation](https://developers.oxylabs.io/products/web-scraper-api/features/localization?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877) for the `geo_location` parameter to learn more about the correct values.

Also, here’s what changing the locale parameter looks like: 

```
payload = {
'source':'google_search',
'query':'newton',
'geo_location': 'Germany',
'locale' : 'en-us'
}
```

To learn more about the potential values of the locale parameter, check the [documentation](https://developers.oxylabs.io/products/web-scraper-api/features/localization/domain-locale?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877), as well.  

If you send the above payload, you’ll receive search results in American English from google.de, just like anyone physically located in Germany would.

### Controlling the number of results

By default, you’ll see the first ten results from the first page. If you want to customize this, you can use these parameters: `start_page`, `pages`, and `limit`.

The `start_page` parameter determines which page of search results to return. The `pages` parameter specifies the number of pages. Finally, the `limit parameter` sets the number of results on each page.

For example, the following set of parameters fetch results from pages 11 and 12 of the search engine results, with 20 results on each page:

```
payload = {
    'start_page': 11,
    'pages': 2,
    'limit': 20,
    ...  # other parameters
}
```

Apart from the search parameters we’ve covered so far, there are a few more you can use to fine-tune your results – see our [documentation](https://developers.oxylabs.io/api-targets/search-engines/google/search/local-search?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877#request-parameter-values) on collecting public Google Search data. 

### Python code for scraping Google search data

Now, let’s put together everything we’ve learned so far – here’s what the final script with the shoes keyword looks like:

```
import requests
from pprint import pprint
payload = {
    'source': 'google_search',
    'query': 'shoes',
    'geo_location': 'Germany',
    'locale': 'en-us',
    'parse': True,
    'start_page': 1,
    'pages': 5,
    'limit': 10,
}


# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('USERNAME', 'PASSWORD'),
    json=payload,
)


if response.status_code != 200:
    print("Error - ", response.json())
    exit(-1)


pprint(response.json())
```

### Export scraped data to a CSV
One of the best Google Scraper API features is the ability to parse an HTML page into JSON. For that, you don't need to use BeautifulSoup or any other library – just send the parse parameter as True. 

Here is a sample payload:

```
payload = {
    'source': 'google_search',
    'query': 'adidas',
    'parse': True,
}
```

When sent to the Google Scraper API, this payload will return the results in JSON. To see a detailed JSON data structure, see our [documentation](https://developers.oxylabs.io/api-targets/search-engines/google/search/search?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877#structured-data). 

The key highlights: 

- The results are in the dedicated results list. Here, each page gets a new entry.
- Each result contains the content in a dictionary key named content. 
- The actual results are in the results key.

Note that there’s a `job_id` in the results.

The easiest way to save the data is by using the Pandas library, since it can normalize JSON quite effectively.

```
import pandas as pd
...
data = response.json()
df = pd.json_normalize(data['results'])
df.to_csv('export.csv', index=False)
```

Alternatively, you can also take note of the `job_id` and send a GET request to the following URL, along with your credentials.

```
http://data.oxylabs.io/v1/queries/{job_id}/results/normalized?format=csv
```

In case you need multiple data formats, you can utilize the [multi-format output](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877) feature to get all result types in a single API response. For example, the following will fetch parsed data, a screenshot of the page, and the raw HTML document:

```
https://data.oxylabs.io/v1/queries/{job_id}/results?type=parsed,png,raw
```



### Handling errors and exceptions
When scraping Google, you can run into several challenges: network issues,  invalid query parameters, or API quota limitations.

To handle these, you can use try-except blocks in your code. For example, if an error occurs when sending the API request, you can catch the exception and print an error message:

```
try:
    response = requests.request(
        'POST',
        'https://realtime.oxylabs.io/v1/queries',
        auth=('USERNAME', 'PASSWORD'),
        json=payload,
    )
except requests.exceptions.RequestException as e:
    print("Error:", e)
```

If you send an invalid parameter, Google Scraper API will return the 400 response code.

To catch these errors, check the status code: 

```
if response.status_code != 200:
    print("Error - ", response.json())
```

Looking to scrape data from other Google sources? [Google Sheets for Basic Web Scraping](https://github.com/oxylabs/web-scraping-google-sheets), [Google Play Scraper](https://github.com/oxylabs/google-play-scraper), [How To Scrape Google Jobs](https://github.com/oxylabs/how-to-scrape-google-jobs), [Google News Scrpaer](https://github.com/oxylabs/google-news-scraper), [How to Scrape Google Scholar](https://github.com/oxylabs/how-to-scrape-google-scholar), [How to Scrape Google Flights with Python](https://github.com/oxylabs/how-to-scrape-google-flights),  [Scrape Google Search Results](https://github.com/oxylabs/scrape-google-python), [Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends)

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Rank tracking | Your position for a keyword, per country and device, over time |
| Competitor SERP analysis | Which domains hold the top results, and with what titles and snippets |
| Keyword research | Related searches, People Also Ask entries and autocomplete suggestions |
| SERP feature monitoring | Featured snippets, local packs, shopping results and ads for a query |
| Brand and reputation monitoring | What appears when someone searches your brand name |
| AI and LLM datasets | Structured search results collected at scale as training or grounding data |

## Why choose Oxylabs?

- **Any location:** country-, city- and device-level targeting, with proxies in 195 countries.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Access handled for you:** CAPTCHA handling, JavaScript rendering and AI-driven fingerprinting are included.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Can I scrape Google search results with plain Python requests?

For a handful of queries, sometimes. At any volume Google rate-limits the IP, returns a consent or
CAPTCHA page, and changes its markup often enough to break hand-written parsers. The API handles
all three.

### How do I get results for a specific country or city?

Use the location parameters shown above. The request is made from that location, so the rankings,
local results and language match what a user there sees.

### How many results can I get per query?

Set the number of results in the payload, within what Google itself returns for the query. Request
further pages with the pagination parameters.

### Can I get parsed results instead of raw HTML?

Yes. Ask for parsed output and the API returns structured JSON — position, title, URL and
description per result — so you don't maintain CSS selectors.

### Is it legal to scrape Google search results?

Scraping publicly available data is generally allowed, but it depends on your jurisdiction, the data
you collect and how you use it. Respect Google's terms, avoid personal data and take legal advice
for your specific project.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877) — all parameters and request samples.
- [How to Scrape Google Search Results](https://oxylabs.io/blog/how-to-scrape-google-search-results?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877) — the companion guide.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877)

Other Google scraping repositories: [Google News Scraper](https://github.com/oxylabs/google-news-scraper), [How To Scrape Google Jobs](https://github.com/oxylabs/how-to-scrape-google-jobs), [How to Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends), [How to Scrape Google Scholar](https://github.com/oxylabs/how-to-scrape-google-scholar), [How To Scrape Google Images](https://github.com/oxylabs/how-to-scrape-google-images), [How to Scrape Google Flights](https://github.com/oxylabs/how-to-scrape-google-flights), [Google Sheets for Basic Web Scraping](https://github.com/oxylabs/web-scraping-google-sheets)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scrape-google-python&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
