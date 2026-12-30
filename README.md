# Retail Sales Analysis Using R

**Student:** Urvesh Prajapati  
**Course:** BDA400  
**Assignment 1:** Markdown Buddy

## AI Assistance Disclosure

ChatGPT (GPT-6.2, December 2026) was used for project planning, Markdown formatting, documentation drafting, R code guidance and debugging.

The main prompts and key AI responses are documented in AI_Appendix.md.

The documentation was revised after reviewing the AI outputs. The R code was executed in Google Colab, numerical results were cross-checked using Google Sheets, and Markdown formatting was reviewed using GitHub Preview.

## Project Overview

This project demonstrates how R and Markdown can be used to analyze retail sales data and document analytical results. The dataset contains five fictional products with their quantities and unit prices.

## Project Objectives

- Create a synthetic retail sales dataset.
- Calculate revenue for each product.
- Calculate total and average revenue.
- Visualize product performance using a bar chart.
- Verify numerical results using Google Sheets.

## Tools and Technologies

- R Programming
- Google Colab
- R Markdown
- Google Sheets
- GitHub
- ChatGPT

## Project Results

| Metric | Result |
|---|---:|
| Total products | 5 |
| Total revenue | $7,495 |
| Average revenue | $1,499 |
| Highest revenue | Laptop — $4,000 |
| Lowest revenue | Mouse — $500 |

## Repository Files

| File | Description |
|---|---|
| README.md | Project overview and documentation |
| Sales_Analysis.Rmd | R Markdown source document |
| Sales_Analysis.html | Rendered analytical report |
| Reflection.md | Personal learning reflection |
| AI_Appendix.md | AI assistance and prompt documentation |

## How to Run the Project

1. Download Sales_Analysis.Rmd.
2. Open it in an R environment with R Markdown and Pandoc installed.
3. Run rmarkdown::render("Sales_Analysis.Rmd").
4. Open the generated HTML report.

## Verification

The five individual revenue calculations, total revenue and average revenue were cross-checked using Google Sheets. All seven numerical results matched the R output.

## Conclusion

This project demonstrates the importance of clear documentation, reproducible analysis, independent verification and responsible AI assistance in data analytics.
