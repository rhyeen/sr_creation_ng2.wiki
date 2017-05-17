Points: 40
___
Assigned to: NA
___
Dependencies: NA
___
[Link to proposal]()

## User Story

As a user, I want to be able to export my campaigns into a Google Doc or Markdown page.

## Description

* One of the advanced page options is to export.
    * An export can be done from any page, but it only exports information at and below that page in the hierarchy.
* The user can choose to export as a Google Doc, Markdown single page, Markdown linked pages (only this latter option can be used to reimport).

The export has several steps, in no particular order and not perfectly defined here:

1. Determine a non-cyclic graph through all pages/images/details/etc (i.e. IDs) in the hierarchy.
2. Order IDs by hierarchy, where possible, then by rank (determined by the parent page's order of the links).
3. Retrieve each id's data from the back-end.
4. Convert data into exported format.
5. Merge data into a single document, and download the document.