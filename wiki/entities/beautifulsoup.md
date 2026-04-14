---
title: BeautifulSoup
type: entity
tags: [python, web-scraping, html-parsing, beautifulsoup]
sources: [webscraping-notes]
created: 2026-04-13
updated: 2026-04-13
---

# BeautifulSoup

HTML/XML parser for Python. Represents the document as a navigable tree. Typically used with [[entities/requests-lib]] to fetch then parse. See [[topics/python]].

---

## Setup

```python
from bs4 import BeautifulSoup
import requests

response = requests.get(url)
soup = BeautifulSoup(response.text, 'html.parser')
```

---

## Navigation

```python
soup.title          # <title> tag
soup.h3             # first <h3>
soup.prettify()     # pretty-print full HTML

tag.name            # tag name: 'a', 'tr', 'p', etc.
tag.parent          # parent element
tag.attrs           # dict of attributes: {'id': 'foo', 'class': [...]}
tag['href']         # specific attribute
tag.string          # text content (bs4 NavigableString — cast to str() if needed)
```

---

## Finding Elements

```python
# All matches
soup.find_all('a')                          # all <a> tags
soup.find_all(['tr', 'td'])                 # multiple tag types
soup.find_all(id='flight')                  # by attribute
soup.find_all(href=True)                    # elements that have an href
soup.find_all(string="Florida")             # by text content

# First match only
soup.find('a')
soup.find(id='boldest')
soup.find('a', attrs={'class': 'nav'})

# Lambda filter
soup.find_all(lambda tag: tag.name == 'a' and not tag.has_attr('href'))
```

---

## Extracting Text / Links

```python
links = soup.find_all('a')
for link in links:
    print(link.text)       # visible text
    print(link['href'])    # URL
```

> [!warning] `tag.string` returns `None` if the tag has multiple children. Use `tag.get_text()` for robust text extraction from any tag.

> [!gap] No notes on `lxml` parser (faster than `html.parser`) or `selenium`/`playwright` for JavaScript-rendered pages.
