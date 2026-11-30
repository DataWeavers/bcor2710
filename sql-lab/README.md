# SQL Lab

A browser-based SQL workspace for BCOR 2710 (Business Information Technology) at Loyola Marymount University, used in the database sessions (D1 to D5), Assignment 3 and Exam 4.

It holds a real SQLite engine (sql.js, MIT license) inside one web page. Students see their tables and relationships the way Access shows them, run SQL, and keep everything in their own browser. Nothing is sent anywhere.

## Using it

Open `index.html` from the Pages link for this folder, or open the file itself in any browser. No install, login or server is needed.

- **Relationships** draws the ERD: primary and foreign keys, with 1 and ∞ or crow's foot line ends. Hovering a column shows what it means. In a database you build, drag a column onto another table's primary key (or a primary key onto another table's title) to relate them; **Arrange** lays the tables out again.
- **Design** builds tables and relationships without SQL, the way Access's table designer and Relationships window did: column names, types (text, integer, real, date, yes/no), primary keys (one column or two), required fields, and what each column means. Relationships are one-to-many or one-to-one with a real foreign key, or a sketch with any cardinality and no keys yet (for drawing an ERD before keys are taught; a many-to-many sketch waits for a composite entity). Every change runs real SQL, shown in a log.
- **Browse** shows each table's rows, with "What the columns mean" above them. In a database you build, it also adds and deletes rows, and explains in plain words when a row breaks a rule.
- **Query** runs SQL (Ctrl/⌘ + Enter). Each result shows its row count, including "0 rows" when a query finds nothing.
- **New database** is where the lab opens: an empty database, on the Design tab, for building your own tables. Course databases are not built in. Instructors hand them out as `.db` files (for example `Bluff Trail Outfitters.db`, the company from the Odoo ERP lab) and students load them with **Open a database file**. `?tab=query` (or `rel`, `design`, `browse`) picks the opening tab; older `?db=empty` links still work.
- **Download my copy** saves the database with your changes, including the diagram layout and relationship names; **Open a database file** reopens it later or loads a database someone gave you.
- **Save queries (.sql)** and **Open queries (.sql)** move query text between computers. Query text is also kept in the browser automatically.
- **Copy schema for AI** copies the table definitions only (no data rows) to paste into an AI tool.

## Your name and what the file records

The first time the lab opens in a browser it asks for a first name and a last name (or "Skip for now"). **Download my copy** then saves, inside the .db file: the owner's name, who else's file it passed through, and a build log with timestamps, active time, design steps, queries run, and pastes into the SQL box (sizes and fingerprints, not the text). The log is chained with SHA-256 so edits to it can be detected. **Save queries (.sql)** adds a stamp line at the top. **What this file records** in the page header shows the student exactly what is saved. Nothing is sent anywhere; the instructor reads it from submitted files with `sqllab_checker.py`.

## Checking a browser

`check.html` is the same page with a built-in test. It includes the Bluff Trail Outfitters data for testing and runs 25 checks when it opens and lists PASS or FAIL at the top. Use it on a new computer or browser before class.
