## Do IPCC produce figure lists

In reports?

SYR:SPM - No

Online?

**Note:** 

1. Doesn't give completeness as assets can be used for tables.
2. Web is different from print (in only minor, format specific context)
3. Two images or more can be used to make one figure

## Filepath patterns

Asset path patterns depending on report type.

https://github.com/TIBHannover/climate-knowledge-graph/issues/129

Note: When wikitext using ``File:`` it renders in MediaWiki as Capitalised link ``[[File:downloads`` turns to ``[[File:Downloads`` the same is for http to Http.

NB: need to be aware we MediaWiki rendering is converting _ to "%20" underscore to space character. Original image is https://www.ipcc.ch/site/assets/uploads/sites/3/2019/11/IPCC-SROCC-TS_1.jpg renderes in HTML as https://www.ipcc.ch/site/assets/uploads/sites/3/2019/11/IPCC-SROCC-TS%201.jpg

From Wiki Page: https://test.kewl.org/wiki/IPCC:Sr15:Chapter:Spm

NB: From: https://test.kewl.org/wiki/IPCC:Wg1:Chapter:Atlas '[[IPCC:Wg1:Figures:Atlas:Figure-atlas-25|Wg1:Figures:Atlas:Figure-atlas-25]]' Note: Sometimes there are download links to the assets. We need to decide what to do with these.

### Table of link patterns

Made with Table Generator: https://www.tablesgenerator.com/markdown_tables

| Source CMS type | Report (Chapter) | MediaWiki | Link pattern wikitext source (Not parsed HTML) | Notes | Review status |
|---|---|---|---|---|---|
| Gatsby | SYR/SPM | https://test.kewl.org/wiki/IPCC:Syr | `[[File:downloads/figures/summary-for-policymakers/IPCC_AR6_SYR_SPM_Figure1.png]]` |  | Correct SW 20 Feb |
| Gatsby | SYR/Longer report | https://test.kewl.org/wiki/IPCC:Syr:Longer-report | `[[File:../downloads/figures/IPCC_AR6_SYR_Table_2_2.png]]` |  |  |
|  |  | - | `File:https://ipcc.ch/report/ar6/wg3/downloads/figures/IPCC AR6 SYR Table Figure 2 5.png` | With no square brackets. Only 1 instance. | @mrchristian I cannot find this? |
|  |  |  | `[[File:https://ipcc.ch/report/ar6/wg3/downloads/figures/IPCC_AR6_SYR_Table_Figure_2_5.png]]` |  |  |
| Gatsby | WGI/SPM | https://test.kewl.org/wiki/IPCC:Wg1:Chapter:Summary-for-policymakers | `[[File:../../downloads/figures/IPCC_AR6_WGI_SPM_Figure_1.png]]` |  |  |
| Gatsby | WGI/TS | https://test.kewl.org/wiki/IPCC:Wg1:Chapter:Technical-summary | `[[File:https://ipcc.ch/report/ar6/wg1/downloads/figures/IPCC_AR6_WGI_TS_Figure_1.png]]` |  |  |
| Gatsby | WGI/Chapter 1 | https://test.kewl.org/wiki/IPCC:Wg1:Chapter:Chapter-1 | `[[File:https://ipcc.ch/report/ar6/wg1/downloads/figures/IPCC_AR6_WGI_Figure_1_1.png]]` |  |  |
| Gatsby | WGI/Chapter 12 | https://test.kewl.org/wiki/IPCC:Wg1:Chapter:Chapter-12 | `[[File:https://ipcc.ch/report/ar6/wg1/downloads/figures/IPCC_AR6_WGI_Figure_12_1.png]]` |  |  |
|  |  |  | `[[File:https://www.ipcc.ch/report/ar6/wg1/chapter/chapter-12/ch12-web-resources/image/Map_Table_12.3.png]]` |  |  |
|  |  |  | `[[File:../../downloads/figures/IPCC_AR6_WGI_Chapter12_Table_12_1_1.jpg]]` |  |  |
|  | WGI/Atlas | https://test.kewl.org/wiki/IPCC:Wg1:Chapter:Atlas | '[[File:../../downloads/figures/IPCC_AR6_WGI_Atlas_Gemma.jpg]]' |  |  |
|  |  |  | '[[File:https://ipcc.ch/report/ar6/wg1/downloads/figures/IPCC_AR6_WGI_Atlas_CCBox_Figure_1.png]]' |  |  |
|  |  |  | '[[File:../../downloads/figures/IPCC_AR6_WGI_Atlas_Table_Box_Atlas_1_Table_1.jpg]]' |  |  |
|  |  |  | '[[IPCC:Wg1:Figures:Atlas:Figure-atlas-25\|Wg1:Figures:Atlas:Figure-atlas-25]]' Note: Sometimes there are download links to the assets. We need to decide what to do with these. |  |  |
| Gatsby | WGII/SPM | https://test.kewl.org/wiki/IPCC:Wg2:Chapter:Summary-for-policymakers | `[[File:https://ipcc.ch/report/ar6/wg2/downloads/figures/IPCC_AR6_WGII_Figure_SPM_001.png]]` |  |  |
| Gatsby | WGII/TS | https://test.kewl.org/wiki/IPCC:Wg2:Chapter:Technical-summary | `[[File:https://ipcc.ch/report/ar6/wg2/downloads/figures/IPCC_AR6_WGII_Figure_TS_001.png]]` |  |  |
|  |  |  | `[[File:https://ipcc.ch/report/ar6/wg2/downloads/figures/IPCC_AR6_WGII_Figure_TS_013a]]` | Maybe an error? Only occurence, .png missing |  |
| Gatsby | WGII/Chapter 2 | https://test.kewl.org/wiki/IPCC:Wg2:Chapter:Chapter-2 | `[[File:https://ipcc.ch/report/ar6/wg2/downloads/figures/IPCC_AR6_WGII_Figure_2_001.png]]` |  |  |
|  |  |  | `[[File:https://www.ipcc.ch/report/ar6/wg2/downloads/figures/IPCC_AR6_WG2_Chapter2_Table_2_3_1.png]]` |  |  |
| Gatsby | WGII/Cross-Chapter Paper 1 | https://test.kewl.org/wiki/IPCC:Wg2:Chapter:Ccp1 | `[[File:https://ipcc.ch/report/ar6/wg2/downloads/figures/IPCC_AR6_WGII_Figure_CCP1_001.png]]` |  |  |
| Gatsby | WGIII/SPM | https://test.kewl.org/wiki/IPCC:Wg3:Chapter:Summary-for-policymakers | `[[File:https://ipcc.ch/report/ar6/wg3/downloads/figures/IPCC_AR6_WGIII_Box_SPM_1_Figure_1.png]]` |  |  |
| Gatsby | WGIII/TS | https://test.kewl.org/wiki/IPCC:Wg3:Chapter:Technical-summary | `[[File:https://ipcc.ch/report/ar6/wg3/downloads/figures/IPCC_AR6_WGIII_Figure_TS_1.png]]` |  |  |
|  |  |  | `[[File:https://www.ipcc.ch/report/ar6/wg3/chapter/technical-summary/ts-web-resources/image/1.jpg]]` |  |  |
| Gatsby | WGIII/Chapter 9 | https://test.kewl.org/wiki/IPCC:Wg3:Chapter:Chapter-9 | `[[File:https://ipcc.ch/report/ar6/wg3/downloads/figures/IPCC_AR6_WGIII_Box_9_1_Figure_1.png]]` |  |  |
|  |  |  | `[[File:../../downloads/figures/IPCC_AR6_WGIII_Table_9_5.png]]` |  |  |
| Gatsby | WGIII/Chapter 16 | https://test.kewl.org/wiki/IPCC:Wg3:Chapter:Chapter-16 | `[[File:https://ipcc.ch/report/ar6/wg3/downloads/figures/IPCC_AR6_WGIII_Box_16_3_Figure_1.png]]` |  |  |
| WordPress | SR1.5/SPM | https://test.kewl.org/wiki/IPCC:Sr15:Chapter:Spm | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/2/2019/02/SPM1_figure-final-947x1024.png]]` |  |  |
| WordPress | SR1.5/Chapter 1 | https://test.kewl.org/wiki/IPCC:Sr15:Chapter:Chapter-1 | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/2/2019/01/Chapter-1-figure-1-1024x568.png]]` |  |  |
|  |  |  | `[[File:../../../site/assets/uploads/sites/2/2019/10/chapter_1_SM.jpg]]]` | maybe not necessary? thumb for download |  |
| WordPress | SR1.5/Chapter 3 | https://test.kewl.org/wiki/IPCC:Sr15:Chapter:Chapter-3 | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/2/2018/11/Figure-3.1-update-1024x693.jpg]]` |  |  |
|  |  |  | `[[File:../../../site/assets/uploads/sites/2/2019/09/3sm-463x600.jpg]]]` | maybe not necessary? thumb for download |  |
| WordPress | SRCCL/SPM | https://test.kewl.org/wiki/IPCC:Srccl:Chapter:Summary-for-policymakers | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/4/2019/11/SPM1-approval-v7-USletter-791x1024.png]]` |  |  |
|  |  |  | `[[File:../../../site/assets/uploads/sites/4/2019/11/08112019_Table_Erata_3_Open-sans-1024x564.png]]` |  |  |
|  |  |  | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/4/2019/11/SPM4B-approval-v4-USletter-791x1024.jpg]]` |  |  |
| WordPress | SRCCL/Chapter 2 | https://test.kewl.org/wiki/IPCC:Srccl:Chapter:Chapter-2 | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/4/2020/01/C2_Box-2.1-Figure-1_Final-1024x791.jpg]]` |  |  |
|  |  |  | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/4/2019/11/Figure-2.1-1024x504.png]]` |  |  |
|  |  |  | `[[File:../../../site/assets/uploads/sites/4/2020/01/table-2.5.png]]` |  |  |
| WordPress | SRCCL/Chapter 7 | https://test.kewl.org/wiki/IPCC:Srccl:Chapter:Chapter-7 | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/4/2019/12/7.1.jpg]]` |  |  |
|  |  |  | `[[File:../../../site/assets/uploads/sites/4/2020/01/table-7.2-a.png]]` |  |  |
| WordPress | SROCC/SPM | https://test.kewl.org/wiki/IPCC:Srocc:Chapter:Summary-for-policymakers | `[[File:../../../site/assets/uploads/sites/3/2019/10/SPM-icons.jpg]]` |  |  |
|  |  |  | `[[File:../../../site/assets/uploads/sites/3/2019/10/SPM-Icon-xxoo.png]]` |  |  |
|  |  |  | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/3/2019/12/SROCC_SPM1_Final_RGB-2319x3000.jpg]]` |  |  |
| WordPress | SROCC/TS | https://test.kewl.org/wiki/IPCC:Srocc:Chapter:Technical-summary | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/3/2019/11/IPCC-SROCC-TS_2.jpg]]` NB: need to be aware we MediaWiki rendering is converting _ to  "%20" underscore to space character. Original image is https://www.ipcc.ch/site/assets/uploads/sites/3/2019/11/IPCC-SROCC-TS_1.jpg renderes in HTML as https://www.ipcc.ch/site/assets/uploads/sites/3/2019/11/IPCC-SROCC-TS%201.jpg |  |  |
| WordPress | SROCC/Chapter 3 | https://test.kewl.org/wiki/IPCC:Srocc:Chapter:Chapter-3-2 | `[[File:https://www.ipcc.ch/site/assets/uploads/sites/3/2019/10/IPCC-SROCC-CH_3_1.jpg]]` |  |  |
|  |  |  | `[[File:../../../site/assets/uploads/sites/3/2019/10/table3.1.png]]` |  |  |
|  | SROCC/Cross-Chapter-Box 9 | https://test.kewl.org/wiki/IPCC:Srocc:Chapter:Cross-chapter-box-9-integrative-cross-chapter-box-on-low-lying-islands-and-coasts | '[[File:https://www.ipcc.ch/site/assets/uploads/sites/3/2019/11/IPCC-SROCC-CCB_9_1.jpg]]' |  |  |

### Detected file types
* png
* jpg

### Detected paths
* Absolute paths to https://ipcc.ch/
* Absolute paths to https://www.ipcc.ch/
* Relative paths to downloads/...
* Relative paths to ../downloads/...
* Relative paths to ../../../site/assets/...

### Assets to be removed

SYR:Longer-Report https://test.kewl.org/wiki/IPCC:Syr:Longer-report 

[Syr:Downloads:Report:Ipcc_ar6_syr_longerreport.pdf](https://test.kewl.org/w/index.php?title=IPCC:Syr:Downloads:Report:Ipcc_ar6_syr_longerreport.pdf&action=edit&redlink=1)

Gatsby reports:
* All links underneath assets, like `[https://www.ipcc.ch/figures/figure-2-5 ]`
* Links like `[[IPCC:Wg1:Figures:Summary-for-policymakers:Figure-spm-5|Wg1:Figures:Summary-for-policymakers:Figure-spm-5]]` or `[[IPCC:Wg2:Figures:Summary-for-policymakers:Figure-spm-1|Wg2:Figures:Summary-for-policymakers:Figure-spm-1]]`

