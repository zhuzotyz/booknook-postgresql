# BookNook: PostgreSQL Online Bookstore Database

Final project 
**Author:** [Dilnaz Nurgaliyeva], [02-P]

## 1. Topic

BookNook is a small online bookstore in Kazakhstan. The database stores the book catalogue, authors, categories, customers, orders and the books inside each order. The goal is to answer questions such as:

- Which categories and authors bring the most revenue?
- Which customers spend the most, and which never ordered?
- Which books are sold out, overpriced for their category, or best-sellers?
- How does revenue change month by month?

## 2. Database structure

```mermaid
erDiagram
    categories ||--o{ books : "has"
    authors    ||--o{ books : "writes"
    customers  ||--o{ orders : "places"
    orders     ||--|{ order_items : "contains"
    books      ||--o{ order_items : "appears in"
```

| Table | Rows | Purpose |
|---|---|---|
| `categories` | 6 | Book genres |
| `authors` | 20 | Author name and country |
| `books` | 42 | Title, author, category, price (KZT), year, pages, stock |
| `customers` | 60 (57 after cleaning) | Name, city, signup date, email |
| `orders` | 220 (215 after cleaning) | One row per order: customer, date, status |
| `order_items` | 469 | Lines of an order: book, quantity, price paid |

`order_items` is a junction table: one order has many books, and one book appears in many orders (many-to-many).
Constraints used: `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`, `ON DELETE CASCADE`.

## 3. Data quality: the data is intentionally imperfect

Like real business data, the dataset contains problems that the project finds and fixes in `data cleaning`:

| Problem | Example | Fix |
|---|---|---|
| Missing values (NULL) | 4 customers without a city, 3 without an email, books without pages or year | `IS NULL`, `COALESCE`, `UPDATE` |
| Inconsistent text | `almaty`, `ASTANA`, `Almaty ` (extra spaces) | `TRIM`, `INITCAP`, `UPDATE` |
| Duplicate customers | Same person registered twice, once in capitals with a trailing space | `ROW_NUMBER() OVER (PARTITION BY ...)`, safe `DELETE` |
| Wrong value | One book priced 10x too high | `HAVING` against average price paid, `UPDATE` |
| Outlier | One order line with quantity 20 | Investigated, kept (can be a bulk order) |
| Empty orders | 5 orders with no items | `LEFT JOIN ... IS NULL`, `DELETE` |
| Never sold | 3 books and 6 customers with no orders | Used in Q11, Q12, Q18 |

## 4. Main queries

- **13 / 14** revenue per customer and per author (4-5 table joins).
- **19 / 4** books priced above their own category average (correlated subquery vs window function).
- **26** customers who bought both a Classic and a Sci-Fi book (INTERSECT).
- **3** top 3 most expensive books in each category (ROW_NUMBER).
- **6 / 7** monthly revenue, running total and month-over-month change.
- **8** customer spend ranking split into quartiles with NTILE(4).

Revenue is always `quantity * unit_price`, with cancelled orders excluded.

## 5. Source credits

The same data is also available as CSV files in `data/` (same column order as the tables) if you prefer **Import/Export Data** in pgAdmin.
- The dataset is **synthetic and created by claude**. Book titles and author names are real, publicly known facts; publication years and page counts are approximate.
- Prices, stock, customers, orders and dates are randomly generated (fixed random seed) and do not represent a real business. Data errors (NULLs, duplicates, typos) were added on purpose for the cleaning exercises.

