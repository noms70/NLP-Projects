# Web Scraping

Automated web data extraction using BeautifulSoup and Python.

## Project Overview

**Objective**: Extract structured data from websites and save to CSV format

**Tools**:
- BeautifulSoup4 - HTML parsing
- requests - HTTP requests
- pandas - Data structuring

## Notebook: web_scraping_demo.ipynb

### What This Project Demonstrates

1. Fetching web pages with requests
2. Parsing HTML with BeautifulSoup
3. Navigating DOM structure
4. Extracting specific elements
5. Handling tables and lists
6. Saving data to CSV
7. Error handling

### Basic Scraping Workflow

**Step 1: Fetch the Page**
```python
import requests

url = "https://example.com"
response = requests.get(url)
html_content = response.content
```

**Step 2: Parse HTML**
```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(html_content, 'html.parser')
```

**Step 3: Find Elements**
```python
# By tag
titles = soup.find_all('h1')

# By class
items = soup.find_all('div', class_='product')

# By id
header = soup.find(id='header')

# CSS selectors
links = soup.select('a.external-link')
```

**Step 4: Extract Data**
```python
# Text content
text = element.get_text()

# Attributes
link = element['href']
img_src = element['src']

# Nested elements
price = item.find('span', class_='price').get_text()
```

**Step 5: Structure and Save**
```python
import pandas as pd

# Create DataFrame
df = pd.DataFrame(data_list)

# Save to CSV
df.to_csv('output.csv', index=False)
```

## Examples from Notebook

### Example 1: News Headlines

**Target**: Extract headlines and links from news website

```python
# Fetch page
response = requests.get('https://edition.cnn.com/world')
soup = BeautifulSoup(response.content, 'html.parser')

# Find headline elements
headlines = soup.find_all('span', class_='headline')

# Extract data
data = []
for headline in headlines:
    title = headline.get_text().strip()
    link = headline.find_parent('a')['href']
    data.append({'Headline': title, 'Link': link})

# Save
df = pd.DataFrame(data)
df.to_csv('news.csv', index=False)
```

**Output**: cnn_war_deepseek_news.csv
- Headlines about wars
- Associated URLs

### Example 2: HTML Tables

**Target**: Extract data from HTML tables

```python
# Find table
table = soup.find('table')

# Extract headers
headers = [th.get_text().strip() for th in table.find_all('th')]

# Extract rows
rows = []
for tr in table.find_all('tr')[1:]:  # Skip header row
    cells = [td.get_text().strip() for td in tr.find_all('td')]
    rows.append(cells)

# Create DataFrame
df = pd.DataFrame(rows, columns=headers)
```

**Output**: table_data.csv
- Company names
- Contact persons
- Countries

## Technical Details

### HTML Structure Basics

**Common Tags**:
- `<h1>` to `<h6>`: Headings
- `<p>`: Paragraphs
- `<a>`: Links (href attribute)
- `<div>`: Divisions/containers
- `<span>`: Inline containers
- `<table>`, `<tr>`, `<td>`: Tables
- `<ul>`, `<li>`: Lists

**Attributes**:
- `class`: Styling class (can be multiple)
- `id`: Unique identifier
- `href`: Link URL
- `src`: Image/resource source

### BeautifulSoup Methods

**Finding Elements**:
```python
# Single element
soup.find('tag')
soup.find('tag', class_='classname')
soup.find(id='element-id')

# Multiple elements
soup.find_all('tag')
soup.find_all('tag', limit=10)

# CSS selectors
soup.select('.classname')
soup.select('#id')
soup.select('tag.class')
```

**Navigation**:
```python
# Parent
element.parent

# Children
element.children
element.find_all()

# Siblings
element.next_sibling
element.previous_sibling
```

**Extraction**:
```python
# Text
element.get_text()
element.text
element.string

# Attributes
element['href']
element.get('href')
element.attrs
```

## Best Practices

### 1. Respect Website Policies

**Check robots.txt**:
```
https://example.com/robots.txt
```

**Add delays**:
```python
import time
time.sleep(2)  # Wait 2 seconds between requests
```

**Use headers**:
```python
headers = {
    'User-Agent': 'Mozilla/5.0 (Educational Project)'
}
response = requests.get(url, headers=headers)
```

### 2. Error Handling

```python
try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()  # Raise error for bad status
    soup = BeautifulSoup(response.content, 'html.parser')
except requests.exceptions.RequestException as e:
    print(f"Error fetching {url}: {e}")
except Exception as e:
    print(f"Error parsing: {e}")
```

### 3. Data Validation

```python
# Check if element exists
element = soup.find('div', class_='price')
if element:
    price = element.get_text()
else:
    price = 'N/A'

# Clean data
text = text.strip()
text = text.replace('\n', ' ')
```

## Common Use Cases

**E-commerce**:
- Price monitoring
- Product availability
- Review collection
- Competitor analysis

**News Aggregation**:
- Headline collection
- Article links
- Author information
- Publication dates

**Research**:
- Academic paper metadata
- Conference listings
- Dataset discovery
- Citation tracking

**Real Estate**:
- Listing prices
- Property features
- Location data
- Market trends

## Advanced Techniques

### Handling Pagination

```python
base_url = "https://example.com/page="
all_data = []

for page in range(1, 11):  # Scrape 10 pages
    url = f"{base_url}{page}"
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')
    
    # Extract data from page
    page_data = extract_data(soup)
    all_data.extend(page_data)
    
    time.sleep(1)  # Rate limiting
```

### Dynamic Content (JavaScript-rendered)

For JavaScript-heavy sites, use Selenium:
```python
from selenium import webdriver

driver = webdriver.Chrome()
driver.get(url)
html = driver.page_source
soup = BeautifulSoup(html, 'html.parser')
driver.quit()
```

## Datasets Generated

### cnn_war_deepseek_news.csv
- War-related news headlines
- Article URLs
- Demonstrates news scraping

### table_data.csv
- Company information
- Contact details
- Country locations
- Demonstrates table extraction

## Legal and Ethical Considerations

**Legal**:
- Check website terms of service
- Respect copyright
- Don't scrape personal data without consent
- Follow GDPR/privacy regulations

**Ethical**:
- Don't overload servers
- Add reasonable delays
- Identify your bot (User-Agent)
- Cache results to avoid re-scraping
- Use APIs when available

**When NOT to Scrape**:
- API is available (use that instead)
- Terms of service prohibit it
- Site explicitly blocks bots
- Data is copyrighted
- Personal/private information

## Troubleshooting

**Issue**: Empty results
**Solution**: Check if elements exist, verify selectors

**Issue**: Request blocked
**Solution**: Add headers, use delays, check robots.txt

**Issue**: Encoding errors
**Solution**: Specify encoding in response.text

**Issue**: Changed HTML structure
**Solution**: Re-inspect page, update selectors

## Dependencies

```
beautifulsoup4>=4.10
requests>=2.26
pandas>=1.3
lxml>=4.6  # Optional, faster parser
```

## Resources

- BeautifulSoup Docs: https://www.crummy.com/software/BeautifulSoup/bs4/doc/
- Requests Docs: https://docs.python-requests.org/
- Web Scraping Tutorial: https://realpython.com/beautiful-soup-web-scraper-python/
- Legal Guide: https://benbernardblog.com/web-scraping-and-crawling-are-perfectly-legal-right/

## Alternatives

**When BeautifulSoup is not enough**:
- Scrapy: Full scraping framework
- Selenium: JavaScript-rendered content
- Playwright: Modern browser automation
- API: Always check for official API first

---

This project demonstrates ethical and practical web scraping techniques.
