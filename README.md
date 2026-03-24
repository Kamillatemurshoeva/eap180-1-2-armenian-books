# Armenian books — EAP180/1/2

Scraper and structured metadata dataset for the **Armenian books (Հայ գիրք)** collection from the **British Library Endangered Archives Programme**, as part of the **Open Data Armenia** project.

## About

This repository is part of **Open Data Armenia**, an initiative focused on collecting, structuring, and publishing open metadata about Armenian heritage collections around the world.


## Source

- Collection: Armenian books (Հայ գիրք)
- ID: EAP180/1/2
- Years: 1801–1850
- URL: https://eap.bl.uk/collection/EAP180-1-2/search

## Output

- eap180_1_2_clean.csv
- eap180_1_2_clean.jsonl

## Columns

- item_title
- item_url
- reference
- year
- english_description
- related_people

## Notes
Some fields were not kept as separate columns because they are constant or not analytically useful for this dataset.

language: Armenian  
script: Armenian  
material: paper  

## Run

pip install -r requirements.txt  
python main.py  

## Rights

All rights belong to their respective owners and source institutions.
This repository is part of Open Data Armenia.
