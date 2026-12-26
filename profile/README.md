# JDcard · PVC card printing resources

[JDcard](https://www.vipcardjd.com/) is the custom card brand of **Hangzhou Gold Point Technology Co., Ltd.** In Hangzhou, China, we print PVC business cards, membership and physical gift cards, staff IDs and event badges for brands, print distributors and event teams.

[Technical Resources](https://www.vipcardjd.com/technical-resources) · [Factory and processes](https://www.vipcardjd.com/factory) · [Artwork guide](https://www.vipcardjd.com/guides/pvc-card-artwork) · [Order templates](https://www.vipcardjd.com/guides/card-order-toolkit) · [Hugging Face](https://huggingface.co/JDcardOfficial)

## Find the right dataset

The [JDcard data repository](https://github.com/JDcardOfficial/jdcard-pvc-card-datasets) contains **93 English records** drawn from 21 public pages. Use the field guides below to interpret the data or [browse all three datasets online](https://huggingface.co/collections/JDcardOfficial/jdcard-pvc-card-printing-and-procurement).

| Field guide | Records | Questions it helps answer | Preview |
| --- | ---: | --- | --- |
| [Printing specifications](https://github.com/JDcardOfficial/jdcard-pvc-card-datasets/blob/main/jdcard-pvc-card-specifications.md) | 36 | Which dimensions are for trimming, and which include bleed? | [View rows](https://huggingface.co/datasets/hanson453/jdcard-pvc-card-specifications) |
| [Procurement Q&A](https://github.com/JDcardOfficial/jdcard-pvc-card-datasets/blob/main/jdcard-card-procurement-qa.md) | 36 | How do you check barcodes, match photos and plan a reorder? | [View rows](https://huggingface.co/datasets/hanson453/jdcard-card-procurement-qa) |
| [Finish selection](https://github.com/JDcardOfficial/jdcard-pvc-card-datasets/blob/main/jdcard-pvc-card-finishes.md) | 21 | Which artwork layers and physical samples does a finish need? | [View rows](https://huggingface.co/datasets/hanson453/jdcard-pvc-card-finishes) |

## Check membership card numbers before printing

If the file says `000127` and the register reads `127`, compare the export, scanner output and checkout import before you approve the run. See **QA-014** in the procurement dataset.

[Get the offline Excel checker](https://www.vipcardjd.com/technical-resources#card-number-check) · [See a 5,000-card order split across two designs](https://www.vipcardjd.com/products/membership-vip#card-number-check)

Paste the ID and scan columns as text to preserve leading zeros. The workbook checks up to 5,000 current IDs for duplicates and compares them with up to 5,000 previously assigned IDs. Use fictional IDs in public examples and test a printed sample on the actual reader.

## Check a design before sending it to print

For a **matte black J001 business card with a glossy logo**, start with the approved template. For the 88 × 51 mm trim, center the design on a 92 × 55 mm canvas. Put the gloss logo on a separate vector layer, then check the physical proof under angled light. The J001 stock does not support process CMYK printing. [See the business card guide](https://www.vipcardjd.com/products/business-cards).

## Work with the files

Choose CSV for a spreadsheet or JSONL for a search tool. Both contain the same rows. Keep the record ID, source link and review date with each result. The values describe JDcard products and can change with the stock, design and order size.

For a project review, send the finished size, quantities per design, intended finish and delivery country through [our website](https://www.vipcardjd.com/). Please keep personal data and customer artwork out of public issues.
