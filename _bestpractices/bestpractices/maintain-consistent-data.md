---
title: Maintain consistent data typing
layout: bestpractice_cover
tags:
  - database
  - describe
  - documentation
  - format
  - metadata
step:
  - describe
related:
  - create-a-data
  - preserve-information-keep
  - use-consistant-codes
update:
  - July 01, 2010
author:
  - DataONE Best Practices Working Group
organization: DataONE
org_url: http://www.dataone.org
org_logo: DataONE.png
resource: true
categories: ["Best Practice"]
---



Choose the right data type and precision for data in each column. As examples: (1) use date fields for dates; and (2) use numerical fields with decimal places precision. Comments and explanations should not be included in a column that is meant to include numeric values only. Comments should be included in a separate column that is designed for text. This allows users to take advantage of specialized search and computing functionality and improves data quality. If a particular spreadsheet or software system does not support data typing, it is still recommended that one keep the data type consistent within a column and not mix numbers, dates and text.

## Description Rationale

Strict data typing provides quality control and enables extended analytical procedures such as date calculations and quality assurance procedures.

## Example: check the effect of rounding coordinates

Keep the recorded coordinates when a map or export needs a rounded copy. Count distinct latitude–longitude pairs before and after rounding both columns. Where the source provides a stable record identifier, use it to keep each observation associated with its original row.

The [Dublin cycle-parking example](https://spreadsheettoapp.ai/case-studies/dublin-cycle-parking#check-coordinate-rounding) includes the source CSV and a Python script that tests three levels of precision. In this snapshot, rounding to six, five, and four decimal places gives 1,005, 1,004, and 990 distinct coordinate pairs respectively. At Manor Place, five decimal places makes two recorded coordinate pairs appear as one across three rows. Check those rows against the original values before combining records.
