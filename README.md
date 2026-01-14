# Wikipedia Web Scraper

A Python web scraping project that extracts structured content from Wikipedia pages.  
This tool parses Wikipedia articles and organizes them into a readable format with extracted metadata.

---

## 📌 Project Overview

This project demonstrates web scraping techniques using **BeautifulSoup** to extract and structure information from Wikipedia articles.  
It retrieves article titles, internal links, and hierarchical content (headings and paragraphs) in a well-organized format.

---
## 🗂 Code Structure

The full implementation is available in : 
[Wikipedia Web Scraper](Wekipedia.ipynb)

----

## ✨ Features

- **Article Title Extraction**  
  Extracts the main title of the Wikipedia page

- **Internal Links Collection**  
  Gathers all Wikipedia internal links from the article

- **Hierarchical Content Parsing**  
  Organizes content by sections (`H2`, `H3`, `H4`) and paragraphs

- **Structured Output**  
  Presents data in a clean, readable format with clear section boundaries

- **Comprehensive Metadata**  
  Combines URL, title, links, and content into a single data structure

---

## 📦 Dependencies

- `pandas`
- `numpy`
- `requests`
- `beautifulsoup4`

---


## 🔧 Key Functions

- **`wiki_parser(url)`**  
  Fetches and parses HTML content from a Wikipedia URL

- **`get_artical_title(soup)`**  
  Extracts the main article title

- **`get_external_links(soup)`**  
  Collects all internal Wikipedia links from the article

- **`get_articles(soup)`**  
  Parses and structures article content hierarchically

- **`scrape_wikipedia_article(url)`**  
  Main function that combines all scraping operations

- **`print_wikipedia_article(data)`**  
  Formats and displays the scraped data in a readable way

---

## ▶️ Usage Example

The script successfully scraped the Wikipedia page for **Jayne Middlemiss**, extracting:

- Article title  
- Introduction paragraph  
- Multiple sections with subheadings (Early Life, Career, Personal Life, etc.)  
- **176 internal Wikipedia links**

---

## 📤 Output Format

The extracted data is organized into:

- Title and URL header  
- Introduction paragraphs  
- Hierarchical sections with `H2`, `H3`, and `H4` headings  
- Sorted list of internal Wikipedia links

---

## 📝 Notes

- The scraper respects Wikipedia's structure and stops at common end sections  
  (References, External Links, etc.)

- The tool demonstrates **ethical web scraping practices** by:
  - Using appropriate **User-Agent** headers
  - Following Wikipedia's link structure
  - Organizing data without modifying original content

- This project is intended **for educational purposes** to demonstrate web scraping techniques

---

## 📊 Sample Output

The project successfully extracted and displayed structured information from the **Jayne Middlemiss** Wikipedia page, including:

- Biography
- Career timeline
- Related internal Wikipedia links


