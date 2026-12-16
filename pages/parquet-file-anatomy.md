---
layout: page
title: Anatomy of a Parquet file
description: Click through every structure in a real Parquet layout, from magic bytes, row groups, column chunks, and dictionary and data pages to the page index and footer, then watch a reader use that metadata to skip data.
permalink: /playground/parquet-file-anatomy/
hide: true
hide_title: true
---

Parquet is the storage format underneath Delta Lake, Iceberg, and most lakehouse tables. This model writes a small table to Parquet so you can inspect each structure and see the value it provides. Change the writer settings to watch the layout change, click or drag across the data table to see which physical pages store them (and how that differs from what a query actually scans), and run queries to see how readers use the footer, statistics, dictionaries, bloom filters, and page index to skip data.

{% include interactive.html src="/assets/playgrounds/parquet-file-anatomy.html?embedded=1&context=1" open_src="/assets/playgrounds/parquet-file-anatomy.html" title="Anatomy of a Parquet file simulator" height="1900" class="playground-embed" %}

Reference: [Apache Parquet file format](https://parquet.apache.org/docs/file-format/).
