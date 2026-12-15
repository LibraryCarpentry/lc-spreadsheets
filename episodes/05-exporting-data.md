---
title: Exporting data from spreadsheets
teaching: 10
exercises: 0
authors:
- Christie Bahlai
- Aleksandra Pawlik
contributors:
- Jennifer Bryan
- Alexander Duryee
- Jeffrey Hollister
- Daisie Huang
- Owen Jones
- Ben Marwick
- Sherry Lake
---

::::::::::::::::::::::::::::::::::::::: objectives

- Store spreadsheet data in universal file formats.
- Export data from a spreadsheet to a .csv file.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- What problems are there with Excel files?
- How can we share data from spreadsheets that is useful for a variety of applications?

::::::::::::::::::::::::::::::::::::::::::::::::::


:::::::::::::::::::::::::::::::::::::::: instructor

### Narrative Guidance

- Have the students export their cleaned data as `.csv`. Reiterate again the need for
  data in this format for the other tools we'll be using.

:::::::::::::::::::::::::::::::::::::::::::::::::::

For various reasons, it is not a good idea to store the data you're going to work with for your analyses in Excel
file formats (`*.xls` or `*.xlsx` - depending on the Excel
version) if you are hoping to preserve the data for the long term. Why?

- For one thing, Excel is a **proprietary format**, and it is possible that in
  the future, technology won't exist (or will become sufficiently
  rare) to make it inconvenient, if not impossible, to open the file.
  
  Think about zipdisks. How many old theses in your lab are "backed
  up" and stored on zipdisks? Ever wanted to pull out the raw data
  from one of those? *Exactly.*

- **Other spreadsheet software** may not be able to open files
  saved in a proprietary Excel format.

- **Different versions of Excel** may handle data
  differently, leading to inconsistencies.

<!-- - Finally, more **journals and grant agencies** are requiring you -->

<!--   to deposit your data in a data repository, and most of them **don't -->

<!--   accept Excel format**. It needs to be in one of the formats -->

<!--   discussed here. -->

As an example, do you remember how we talked about how Excel stores **dates** earlier? Turns out there are **multiple defaults for different versions of the software**. And you can switch between them all willy-nilly. So, say you're compiling Excel-stored data from multiple sources. There's dates in each file- Excel interprets them as their own internally consistent serial numbers. When you combine the data, Excel will take the serial number from the place you're importing it from, and interpret it using the rule set for the version of Excel you're using. Essentially, you could be adding a huge error to your data, and it wouldn't necessarily be flagged by any data cleaning methods if your ranges overlap.

Storing data in a **universal**, **open**, **static format** will help deal with this problem. Try **tab-delimited** or **CSV** (more common). CSV files are plain text files where the columns are separated by commas, hence 'comma separated variables' or CSV. The advantage of a CSV over an Excel/SPSS/etc. file is that we can open and read a CSV file using just about any software, including a simple **text editor**. Data in a CSV can also be **easily imported** into other formats and environments, such as SQLite and R. We're not tied to a certain version of a certain expensive program when we work with CSV, so it's a good format to work with for maximum portability and endurance. Most spreadsheet programs can save to delimited text formats like CSV easily, although they complain and make you feel like you're doing something wrong along the way.

To save a file you have opened in Excel in `*.csv` format:

1. From the top menu select 'File' and 'Save as'.
2. In the 'Format' field, from the list, select 'Comma Separated Values' (`*.csv`).
3. Double check the file name and the location where you want to save it and hit 'Save'.

![](fig/excel-to-csv.png){alt='Saving an Excel file to CSV'}

An important note for backwards compatibility: you can open CSVs in Excel!

## A Note on Cross-platform Operability

CSV exporters can use different line endings between records. [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180.html#section-2)
describes a carriage return followed by a line feed (`CRLF`) as the record
separator. Files may also use a line feed alone (`LF`). A quoted field can
contain a line break of its own, so a line in a text editor is not always
one CSV record.

Try opening [this sample CSV with a multiline note](https://spreadsheettoapp.ai/examples/csv-notes-multiline.csv)
in a spreadsheet or CSV reader. A text editor shows five lines including the
header. The CSV reader should show four columns and three data records. The
note for `ML-102` should occupy one cell, with both parts on separate lines.

If a downstream tool needs a different record separator, keep the original
export and use a CSV-aware reader and writer on a copy. Check the headers,
record count, and fields with embedded line breaks after writing. Replacing
line endings throughout the raw file can also change the text inside a
quoted field.

#### A note on Python and `xls`

There are Python packages that can read `xls` files (as well as
Google spreadsheets). It is even possible to access different
worksheets in the `xls` documents.

**But**

- this equates to replacing a (simple but manual) export to `csv` with
  additional complexity/dependencies in the data analysis Python code
- **data formatting best practices STILL apply**
- Is there really a good reason why `csv` (or similar) is not adequate?

:::::::::::::::::::::::::::::::::::::::: keypoints

- Use .csv file format for data storage and processing

::::::::::::::::::::::::::::::::::::::::::::::::::


