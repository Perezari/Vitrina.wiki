Rendered
# Tutorial: Vitrina

This project, "Vitrina," is an application that helps **automatically generate technical drawings** for *corner cabinet parts*. Users input dimensions and select product details through a **user interface**, which then uses *predefined rules* to create a detailed **SVG diagram**. The application can also *import data from Excel* to pre-fill the form and **export these drawings** as *PDF documents*, individually or in batches.


## Visual Overview

```mermaid
flowchart TD
    A0["User Interface & Input Management
"]
    A1["Product Configuration & Rules
"]
    A2["Technical Diagram Renderer (SVG)
"]
    A3["Excel Data Integration & Unit Lookup
"]
    A4["PDF Generation & Batch Export
"]
    A0 -- "Triggers rendering" --> A2
    A0 -- "Retrieves configurations" --> A1
    A0 -- "Loads Excel data" --> A3
    A3 -- "Populates form fields" --> A0
    A0 -- "Initiates PDF export" --> A4
    A1 -- "Provides drawing rules" --> A2
    A2 -- "Generates SVG content" --> A4
    A1 -- "Supplies branding logos" --> A4
```

## Chapters

1. [Technical Diagram Renderer (SVG)](https://github.com/Perezari/Vitrina/wiki/Chapter-1:-Technical-Diagram-Renderer-(SVG))
2. [Product Configuration & Rules](02_product_configuration___rules_.md)
3. [User Interface & Input Management](03_user_interface___input_management_.md)
4. [Excel Data Integration & Unit Lookup](04_excel_data_integration___unit_lookup_.md)
5. [PDF Generation & Batch Export](05_pdf_generation___batch_export_.md)