Vertical Search Engine

A domain-specific search engine (similar to Google Scholar) that retrieves academic publications authored by members of the Centre for Global Learning (CGL) at Coventry University.

👉 Source: https://pureportal.coventry.ac.uk/en/organisations/centre-global-learning

Key Features:
  - Web Crawler
    - Crawls publication data from Coventry University’s Pure Portal
    - Extracts: Title, Authors, Publication year, Publication link, Author (profile) link
    - Follows robots.txt rules and ensures polite crawling
    - Supports periodic crawling (e.g., weekly updates)
  - Text Preprocessing
    - Tokenization
    - Stop-word removal
    - Stemming / normalization
  - Inverted Index
    - Custom-built index (without using Elasticsearch)
    - Efficient term → document mapping
    - Supports incremental updates
  - Query Processor
    - Accepts user queries (short/long, with/without stop words)
    - Applies same preprocessing as documents
    - Retrieves and ranks results based on relevance
    - Outputs structured results similar to academic search engines
  - User Interface
    - CLI-based interface (Python)
    - Displays ranked results with clickable links (if supported)
