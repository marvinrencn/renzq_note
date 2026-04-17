---
title: "Full-Text Search in SQLite: A Practical Guide"
source: "https://medium.com/@johnidouglasmarangon/full-text-search-in-sqlite-a-practical-guide-80a69c3f42a4"
author:
  - "[[Johni Douglas Marangon]]"
published: 2025-07-21
created: 2026-04-12
description: "Full-Text Search in SQLite: A Practical Guide Full-Text Search (FTS) in SQLite is a powerful feature that enables efficient searching through large amounts of text data. Unlike traditional SQL LIKE …"
tags:
  - "clippings"
---
Get unlimited access to the best of Medium for less than $1/week.[Become a member](https://medium.com/plans?source=upgrade_membership---post_top_nav_upsell-----------------------------------------)

[

Become a member

](https://medium.com/plans?source=upgrade_membership---post_top_nav_upsell-----------------------------------------)

![](https://miro.medium.com/v2/resize:fit:1200/format:webp/0*glRtkkvY-wU3awod.jpg)

Full-Text Search (FTS) in SQLite is a powerful feature that enables efficient searching through large amounts of text data. Unlike traditional SQL `LIKE` queries that perform linear scans, FTS uses **sophisticated indexing techniques** to deliver lightning-fast search results with **ranking capabilities**.

This post is inspired by my latest challenge at my job, where my team and I improved a search engine for a help system application. I will dive into basic to advanced techniques around Full-Text Search (FTS) in SQLite.

I recommend you take a loot at the [official documentation](https://www.sqlite.org/fts5.html) before start reading.

## 🏗️ How FTS Works in SQLite

SQLite implements FTS using **virtual tables**, meaning the data isn’t stored like in traditional tables but is managed via a specialized backend module that builds **inverted indexes** rather than traditional B-tree storage, for example.

The inverted index maps each term (token) to a list of row where that term appears — this is the foundation of efficient text search. Think of it like a book’s index, but instead of page numbers, it stores document words and positional information.

See an example:

```c
Inverted Indexes (word → [id:position]):

"database" → [doc1:pos3, doc5:pos12, doc7:pos1]
"search"   → [doc1:pos4, doc3:pos8, doc5:pos13]
"sqlite"   → [doc1:pos1, doc2:pos5, doc7:pos15]
```

The virtual table interface allows FTS to:

- Support INSERT/UPDATE/DELETE operations to maintain indexes.
- Process custom query syntax within WHERE clauses.
- Return results in relevance order by ranking score.

### The Foundation of SQLite FTS

**Virtual Tables**: FTS tables are created using the FTS3, FTS4, or FTS5 module. These tables store text data and an inverted index, which maps words (or tokens) to their locations in the table.

**Tokenization**: Text is broken into tokens (usually words) using a tokenizer. For example, the sentence "The quick brown fox" might be tokenized into \["the", "quick", "brown", "fox"\]. SQLite supports various tokenizers (e.g., `ascii`, `porter`, `unicode61`) to handle different languages or stemming needs.

**Inverted Index**: The FTS module maintains an index that maps each token to the rows and columns where it appears. This enables rapid lookup of documents containing specific words.

**Query Processing**: FTS supports queries using the MATCH operator, which searches the index for tokens. It supports exact matches, phrase searches, prefix searches, and even complex queries with logical operators (e.g., AND, OR, NOT).

**Ranking**: FTS5 includes built-in ranking functions (like bm25) to score results based on relevance, useful for sorting search results.

## Getting Started: Creating an FTS5 Table

Let’s build a practical example, a document search system. You can create an FTS table using the `CREATE VIRTUAL TABLE` statement. You specify the `fts5` module and then define the columns that will store your text data.

```c
CREATE VIRTUAL TABLE documents USING fts5(title,
                                          content);
```

This creates a search-optimized table named `documents` with columns `title` and `content`.

- `documents`: This is the name of your virtual table. You'll interact with it just like a regular table.
- `fts5`: This specifies the Full-Text Search module (version 5).
- `(title, content)`: These are the columns you want to make searchable. When you insert data into `documents`, the content of these columns will be indexed.

Populating the FTS Table.

```c
INSERT INTO documents (title, content)
VALUES ('Understanding Indexes', 'Indexes help speed up searches in large database tables.'),
       ('Getting Started with SQLite', 'SQLite is a lightweight, serverless SQL database engine.'),
       ('Text Search Strategies', 'Explore methods for efficient full-text search in databases.'),
       ('Database Normalization', 'Normalization organizes data to reduce redundancy and improve integrity.'),
       ('SQL Injection Prevention', 'Protect your applications by learning how to prevent SQL injection attacks on the database.');
```

The primary way to search an FTS table is using the `MATCH` operator.

```c
SELECT   *,
         rank
FROM     documents
WHERE    documents match 'sql database'
ORDER BY rank 
LIMIT 10
```

This query will return all rows where the word `sql` and `database` appears in either the `title` or `content` columns. `rank` refers to a relevance score for how well a document matches your search query, is usually a custom column alias computed using the built-in function `bm25()`, which implements the BM25 ranking algorithm.

This is a common approach to getting started with FTS in SQLite.

### Tokenization: How Words Are Split

Tokenizers determine **how input text is broken into searchable terms**. FTS5 supports multiple tokenizers to handle different languages or text processing needs. You can specify a tokenizer when creating the table.

- `'ascii'`: Takes a restrictive approach, treating only ASCII characters (codepoints 0–127) as having special tokenization significance
- `'porter'`: Incorporates the Porter stemming algorithm to reduce words to their root forms (run/runs/running → run)
- `'unicode61'`: Implements tokenization rules based on the Unicode 6.1 standard, the deafult, best for general multilingual text search
- `trigram`: Indexes three-character sequences for partial matching
```c
CREATE VIRTUAL TABLE articles USING fts5(title,
                                      content,
                                      tokenize = 'porter');

-- You can combine multiple tokenizers
CREATE VIRTUAL TABLE articles USING fts5(title,
                                      content,
                                      tokenize = 'porter unicode61');
```

Understanding Tokenization Impact.

```c
-- Example: How different tokenizers handle the same text

 -- ASCII Tokenizer
INSERT INTO articles
VALUES ('Unicode Test', 'Text with café and naïve words'),
       ('Email Test', 'Contact us at support@company.com'),
       ('Mixed Test', 'Product-ID: ABC123 Price: $99.99');

-- Note how non-ASCII characters are treated as token characters
SELECT *
FROM articles
WHERE articles MATCH 'café';

SELECT *
FROM articles
WHERE articles MATCH 'naïve';

-- Trigram Tokenizer
INSERT INTO articles
VALUES ('Partial Matches', 'Searching for substrings within larger words'),
       ('Mixed Content', 'Email: john.doe@example.com Phone: 555-1234');

SELECT *
FROM articles
WHERE articles MATCH 'sub'; -- matches part of "substrings"

SELECT *
FROM articles
WHERE articles MATCH 'doe'; -- matches part of email

-- Porter Tokenizer
INSERT INTO articles
VALUES ('Running Article', 'The athlete is running quickly in the marathon race.'),
       ('Development News', 'The team developed a new algorithm for processing.');

SELECT *
FROM articles
WHERE articles MATCH 'run'; -- matches "running"

SELECT *
FROM articles
WHERE articles MATCH 'develop'; -- matches "developed"
```

This is useful for handling languages with complex word boundaries, specific domain-specific tokenization rules (e.g., chemical formulas, code snippets).

### Synchronizing with Normal Tables

To save space, FTS5 supports external content tables, where the FTS table indexes a regular SQLite table without duplicating its data.

Create a regular table:

```c
CREATE TABLE articles (id INTEGER PRIMARY KEY,
                                  title TEXT, content TEXT);
```

Create an FTS5 table that indexes the regular table:

```c
CREATE VIRTUAL TABLE articles_fts USING fts5(title,
                                             content,
                                             content='articles',
                                             content_rowid='id');
```

Insert data into the regular table:

```c
INSERT INTO articles (title, content)
VALUES ('SQLite Guide', 'A comprehensive guide to SQLite.');
```

Populate the FTS index from regular table:

```c
INSERT INTO articles_fts (rowid, title, content)
SELECT id,
       title,
       content
FROM articles;
```

This allows using `articles_fts` as a search index while the actual data lives in `articles`. This setup reduces storage overhead since the FTS table only stores the index, not the content.

You’ll need to create triggers to keep them in authomatic indexing:

```c
CREATE TRIGGER articles_insert AFTER
INSERT ON articles BEGIN
INSERT INTO articles_fts (rowid, title, content)
VALUES (new.id,
        new.title,
        new.content); END;

CREATE TRIGGER articles_update AFTER
UPDATE ON articles BEGIN
INSERT INTO articles_fts (rowid, title, content)
VALUES (new.id,
        new.title,
        new.content); END;

CREATE TRIGGER articles_delete AFTER
DELETE ON articles BEGIN
DELETE
FROM articles_fts
WHERE rowid = old.id; END;Now, any changes to the articles table automatically update the articles_fts index.
```

This approach is interesting if you have a data in a table and simply need to enhance your search methods.

```c
SELECT
    m.title,
    m.content
FROM articles AS m
JOIN articles_fts AS f ON m.id = f.rowid
WHERE f.articles_fts MATCH 'powerful tool';
```

Now you can search the `articles_fts` table and join back to `` articles` `` for the actual data.

### Ranking Customization (FTS5):

You can influence the BM25 ranking by providing custom weights for columns and even for specific phrases.

See and example:

```c
-- Example of custom column weights
CREATE VIRTUAL TABLE articles USING fts5(title,
                                         content,
                                         bm25(0.5, 1.0));
-- Here, 'content' (column index 1) has twice the weight of 'title' (column index 0)
```

### FTS5 Table with UNINDEXED Metadata Fields

An FTS5 table in SQLite can leverage the `UNINDEXED` column option to store additional metadata alongside the indexed text content without increasing the size of the full-text index itself.

```c
CREATE VIRTUAL TABLE articles USING fts5(title,
                                         content,
                                         author UNINDEXED,
                                         published_at UNINDEXED,
                                         url UNINDEXED);
```

What This Means

- `title` and `content` → **Indexed** for full-text search.
- `author`, `published_at`, `url` → **Stored** but **not indexed**, so

You can still retrieve and display them in search results.

```c
INSERT INTO articles (title, content, author, published_at, url) VALUES
(
  'Understanding SQLite FTS',
  'SQLite FTS5 provides powerful tools for text searching.',
  'Jane Doe',
  '2025-07-17',
  'https://example.com/sqlite-fts'
);
```
```c
SELECT title,
       author,
       published_at,
       url
FROM articles
WHERE articles MATCH 'tools';
```

This returns rows where `title` or `content` match `"tools"`, but still includes the `author`, `published_at`, and `url` fields in the output.

## 📝 Querying Data

You insert data into an FTS table just like a regular table using the `INSERT INTO` statement and refine your searches using various operators.

### Boolean Operators:

FTS supports standard boolean operators for more precise searches:`**AND**` **(or space):** Both terms must be present.

```c
SELECT *
FROM articles
WHERE articles MATCH 'sqlite AND database';

-- Equivalent to:

SELECT *
FROM articles
WHERE articles MATCH 'sqlite database';

-- This also works
SELECT *
FROM articles('sqlite database');
```

`**OR**`**:** Either term can be present.

```c
SELECT *
FROM articles
WHERE articles MATCH 'sqlite OR database';
```

`**NOT**` **(or** `**-**`**):** Exclude documents containing a term.

```c
SELECT *
FROM articles
WHERE articles MATCH 'sqlite NOT database';

-- Equivalent to:

SELECT *
FROM articles
WHERE articles MATCH 'sqlite -database';
```

### Phrase Searching:

To search for an exact phrase, enclose it in double quotes.

```c
SELECT *
FROM articles
WHERE articles MATCH '"sqlite database"';
```

This matches documents containing the exact phrase “full text”.

### Column-Specific Searching:

You can limit your search to specific columns using the `column_name:term` syntax.

```c
SELECT *
FROM articles
WHERE articles MATCH 'title:database'; -- Search only in the 'title' column

SELECT *
FROM articles
WHERE title MATCH 'database';
```

This searches only the title column for `database`.

### Prefix Searches

FTS5 supports prefix searches using the \* wildcard.

```c
SELECT *
FROM articles
WHERE articles MATCH 'data*';
```

This finds documents where any token starts with "adv" (e.g., "advanced").

### Proximity Searches

Find words close to each other.

```c
-- Words within 5 positions of each other

SELECT *
FROM articles
WHERE articles MATCH 'NEAR(sqlite database, 5)';

-- Multiple terms with proximity

SELECT *
FROM articles
WHERE articles MATCH 'NEAR(sqlite inverted lookup, 5)';
```

This finds documents where appear within ntokens of each other.

### Ranking Results (BM25):

FTS5 includes a built-in ranking algorithm called BM25 (Best Match 25) to sort results by relevance. The BM25 function returns a real number representing the relevance score. Lower scores are more relevant.

```c
SELECT 
    title,
    content,
    bm25(articles) as relevance_score
FROM articles 
WHERE articles MATCH 'sqlite database'
ORDER BY relevance_score;
```

The bm25 score is negative, with smaller (less negative) values indicating higher relevance.

### Ranking Customization (FTS5):

You can influence the BM25 ranking by providing custom weights for columns and even for specific phrases.

```c
SELECT 
    title,
    content,
    bm25(articles, 2.0, 1.0, 0.5, 0.5) as weighted_score
FROM articles 
WHERE articles MATCH 'sqlite database'
ORDER BY weighted_score;
```

FTS5 empowers developers to customize this ranking to better suit their specific application needs.

### Ranking Results by Relevance

The `rank` column is the most straightforward way to get relevance-ordered results from an FTS5 table. You simply include it in your `SELECT` list and use it in your `ORDER BY` clause.

```c
SELECT *,
       rank
FROM articles
WHERE articles MATCH 'SQLite database'
ORDER BY rank;The rank column is an FTS5 feature showing how well each row matches the query
```

This mechanism is fundamental to any application that needs to provide meaningful search results, moving beyond just finding matching terms to prioritizing the best matches.

### Highlighting and Snippet Generation

FTS5 supports functions for generating highlighted text snippets, which are useful for displaying excerpts in user interfaces.

```c
-- Highlight matching terms

SELECT title,
       highlight(articles, 1, '<b>', '</b>') AS highlighted_content
FROM articles
WHERE articles MATCH 'sqlite database';

-- Get snippet with context

SELECT title,
       snippet(articles, 1, '<b>', '</b>', '...', 32) AS snippet
FROM articles
WHERE articles MATCH 'sqlite database';This wraps the found term “SQLite” in <b> tags in the output
```

`highlight()` is for full content display with emphasis.

`snippet()` is for concise summaries with emphasis and context.

`snippet()` is more intelligent than `highlight()`. Instead of returning the entire column, it focuses on returning a small, relevant portion of the text that contains the matched terms, along with some surrounding context. It's designed to give the user a quick glance at *why* a document is relevant without them needing to read the whole thing.

Both functions significantly improve the usability of full-text search by providing immediate visual feedback on the relevance of a document.

## Performance Optimization Index Management

When managing database performance, especially after large data changes, **index management** is crucial. You can perform a few key operations:

```c
-- Force index rebuild (after bulk operations)
INSERT INTO articles(articles) VALUES('rebuild');

-- Optimize index (reduces size and improves performance)
INSERT INTO articles(articles) VALUES('optimize');

-- Check index integrity
INSERT INTO articles(articles) VALUES('integrity-check');
```

**Force index rebuild**: After major operations like bulk inserts or updates, rebuilding an index can restore its efficiency. Think of it like reorganizing a messy bookshelf so you can find books faster.

**Optimize index**: This process shrinks the index size and further boosts performance by removing fragmentation and wasted space. It’s like compacting that bookshelf to make it take up less room and be even more efficient.

**Check index integrity**: Regularly verifying the integrity of your indexes ensures they aren’t corrupted and are working correctly. This is like making sure all the books on your shelf are in good condition and none are missing pages.

## 🔎 Real-World Use Cases

Beyond the theoretical, SQLite’s FTS5 extension truly shines in practical applications, powering robust search functionalities in diverse scenarios.. You can even implement features like highlighted results and content snippets, as demonstrated in the SQL example, to improve readability and user engagemen

### Use Case 1: Blog Search Engine

Imagine building a **blog search engine** where users can quickly find relevant articles. FTS5 allows you to index blog post titles, content, authors, and tags, providing a comprehensive search experience.

```c
-- Complete blog search implementation
CREATE VIRTUAL TABLE blog USING fts5(
    title,
    content,
    author,
    tags,
    tokenize='porter remove_diacritics 1'
);

-- Search with faceted results
SELECT 
    b.id,
    b.title,
    b.author,
    b.published_date,
    highlight(blog, 0, '<mark>', '</mark>') as highlighted_title,
    snippet(blog, 1, '<mark>', '</mark>', '...', 50) as content_snippet,
    bm25(blog) as relevance
FROM blog 
WHERE blog MATCH ?
ORDER BY relevance
LIMIT 20;
```

### Use Case 2: Document Management System

Similarly, for a **document management system**, FTS5 offers a powerful solution for indexing and searching through vast libraries of documents. You can index filenames, content, file types, and categories, enabling advanced filtering and metadata-driven searches.

```c
-- Document indexing with metadata
CREATE VIRTUAL TABLE document USING fts5(
    filename,
    content,
    file_type,
    category,
    tokenize='porter unicode61'
);

-- Advanced search with filters
SELECT 
    d.id,
    d.filename,
    d.file_type,
    d.created_date,
    snippet(document, 1, '<em>', '</em>', '...', 100) as excerpt,
    bm25(document, 1.0, 2.0, 0.5, 0.5) as score
FROM document 
WHERE document MATCH 'file_type: pdf AND (contract OR agreement)'
  AND d.created_date > date('now', '-1 year')
ORDER BY score
LIMIT 50;
```

## 📚 Conclusion

SQLite’s Full-Text Search module is a powerful tool that turns your database into a lightning-fast text search engine. With support for stemming, ranking, and Unicode-aware tokenization, it fits many use cases:

- Blog or document search
- Product catalogs
- Chat/message apps
- Knowledge base indexing

An interesting idea to improve accuracy involves exploring pre-processing functions before inserting text into tables. These functions can sanitize the text, apply stemming, remove accents, and so on.

I encourage you to explore more features in SQLite — it’s an amazing database engine!

I hope this content was helpful. See you next time!

[![Johni Douglas Marangon](https://miro.medium.com/v2/resize:fill:96:96/1*xs_YpaVtUXF_zxzqGGK9Lg.jpeg)](https://medium.com/@johnidouglasmarangon?source=post_page---post_author_info--80a69c3f42a4---------------------------------------)[109 following](https://medium.com/@johnidouglasmarangon/following?source=post_page---post_author_info--80a69c3f42a4---------------------------------------)

Always curious to explore the latest in tech, from AI to cutting-edge web frameworks. Oracle ACE Associate GitHub: [https://github.com/johnidm](https://github.com/johnidm)