Working data, Python scripts, protocol here: [data/authors
](https://github.com/TIBHannover/climate-knowledge-graph/tree/main/data/authors) | Source on [Google Docs](https://docs.google.com/spreadsheets/d/1Rr2EX5dymRFIK-Uxgycn8mp7A456oHlygNqQ6SVoNGQ/edit?gid=0#gid=0) | [From IPCC website](https://apps.ipcc.ch/report/authors/).

[Detailed protocol - copilot](https://github.com/TIBHannover/climate-knowledge-graph/blob/main/data/authors/rdm-protocol.md)

[Dashboard](Working stats: https://tibhannover.github.io/climate-knowledge-graph/dashboard.html )

Data RSEs: Laura Oldenbourg, Simon Worthington

#semanticClimate volunteer contributions: Raquel Perez de Eulate

## Initial scoping of source

* Data sources located - August 2025 https://github.com/TIBHannover/climate-knowledge-graph/issues/33
* Initail Quatification made and published Zenodo https://doi.org/10.5281/zenodo.17516065

## Data collection

* Collection completed from https://apps.ipcc.ch/report/authors/ https://github.com/TIBHannover/climate-knowledge-graph/issues/156
* Manual collection - copy paste

## Experiments: Dashboarding

* @rqpe made a sample dashboard of gender and Global North/Global South comparison https://github.com/rqpe/mapa-data  https://rqpe.github.io/mapa-data/
* Working stats: https://tibhannover.github.io/climate-knowledge-graph/dashboard.html 

## Normalisation

* Uppercase names
* Country names
* Expand role acronyms
* Expand gender acronyms
* Allign all persons to Chapters (some persons only assigned to Report)

Using Python with copilot

Normalisation issue to be dealt with - the roles appear to need mapping and this would need input from IPCC as role names appear to overlap. [Issue #162](https://github.com/TIBHannover/climate-knowledge-graph/issues/162)

# IPCC AR6 Author Roles

| Acronym | Full Name                  | Maps To                    |
|---------|----------------------------|----------------------------|
| CLA     | Coordinating Lead Author   | Coordinating Lead Author   |
| LA      | Lead Author                | Lead Author                |
| RE      | Review Editor              | Review Editor              |
| CWT     | Core Writing Team          | Core Writing Team          |
| Author  | Author                     | Lead Author                |
| Lead    | Lead                       | Coordinating Lead Author   |






