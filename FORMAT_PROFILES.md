---
name: "Format Profiles"
description: "Chi tiết format theo từng nhà xuất bản / BTC hội thảo"
---

# 📐 Format Profiles / Hồ sơ Format

## Profile 1: Kỷ yếu Hội thảo Quốc gia Việt Nam

```yaml
layout: single-column
paper_size: A4
font: Times New Roman
font_size_body: 13
font_size_title: 14-15
font_size_abstract: 12-13
font_size_references: 12
line_spacing: "Exactly 17pt or 1.15-1.3"
margins:
  top: 2.5 cm
  bottom: 2.5 cm
  left: 3.0 cm
  right: 2.0-3.0 cm
first_line_indent: 0.85 cm
page_limit: 7-20 pages
section_numbering: "1. / 1.1 / 1.1.1"
heading_level_1: "Bold"
heading_level_2: "Bold Italic"
heading_level_3: "Italic"
abstract_languages: [Vietnamese, English]
abstract_word_limit: 200-300
citation_style: "APA 7th or TCVN 7302"
file_format: ".doc or .docx"
```

## Profile 2: IEEE Conference

```yaml
layout: two-column
paper_size: US Letter (8.5 x 11 in)
font: Times New Roman
font_size_body: 10
font_size_title: 24
font_size_authors: 11
font_size_abstract: 9 (bold "Abstract")
line_spacing: single
margins:
  top: 0.75 in
  bottom: 1.0 in
  left: 0.625 in
  right: 0.625 in
column_gap: 0.25 in
page_limit: 6-8 pages
section_numbering: "I. / A. / 1)"
heading_level_1: "SMALL CAPS, CENTERED"
heading_level_2: "Italic, Left-aligned"
citation_style: "IEEE numbered [1]"
template_url: "https://www.ieee.org/conferences/publishing/templates.html"
file_format: PDF (via IEEE PDF eXpress)
```

## Profile 3: Springer LNCS / LNBIP

```yaml
layout: single-column
paper_size: A4 (but US Letter accepted)
font: "Computer Modern Roman (LaTeX) or Times New Roman (Word)"
font_size_body: 10
font_size_title: 14 (bold)
line_spacing: single
margins:
  top: 4.75 cm
  bottom: 5.85 cm
  left: 4.4 cm
  right: 4.4 cm
page_limit: 12-15 pages
section_numbering: "1 / 1.1 / 1.1.1"
heading_level_1: "Bold"
heading_level_2: "Bold"
heading_level_3: "Bold Italic"
citation_style: "Springer numbered [1]"
template_url: "https://www.springer.com/gp/computer-science/lncs/conference-proceedings-guidelines"
file_format: PDF + source (LaTeX preferred)
```

## Profile 4: ACM Conference

```yaml
layout: two-column
paper_size: US Letter
font: "Linux Libertine (LaTeX) or Times New Roman (Word)"
font_size_body: 9-10
font_size_title: 14-18
line_spacing: single
margins: defined by template
page_limit: 6-10 pages
citation_style: "ACM (Author, Year) or numbered"
template_url: "https://www.acm.org/publications/proceedings-template"
file_format: PDF
```

## Profile 5: Elsevier Procedia

```yaml
layout: two-column
paper_size: A4
font: Times New Roman
font_size_body: 10
line_spacing: single
page_limit: 6-8 pages
citation_style: "APA 7th or numbered"
template_url: "https://www.elsevier.com/authors/policies-and-guidelines"
file_format: ".doc or .docx"
```