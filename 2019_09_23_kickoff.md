20xx/MM/DD | HOUR hrs MT | NREL

## Action items & key decisions
* Decide which unit processes will best serve as templates for generating the other unit processes
    * Identify appropriate USLCI background flows for linking (where applicable)
    * **[Data Provider]** confirms intent to use USLCI flows where possible to minimize CUTOFFs
    * Discuss de-coupling activities from flows to ensure adherence to updated nomenclature standards
    * Discuss NAICS categorization of processes and technosphere flows to ensure adherence to updated linking standards
    * Discuss Federal Elementary Flow List (FEDEFL) nomenclature mapping to ensure adherence to updated linking standards
  
* **[Data Provider]** should document whether a data review was completed, and if so, who did the review and what kind of review it was
* The updated [USLCI Submission Guidelines](https://github.com/uslci-admin/uslci-content/blob/dev/docs/submission_handbook/00-sub-handbook-landing.md) should be referenced to achieve the target 100% metadata fields completion

## People
* [Insert Data Provider Entity]
  * Entity Representative(s) attending meeting
* NREL
  * Alberta Carpenter
  * Rebe Feraldi (contractor)

## Meeting objectives
* Clarify roles and expectations
* Introduce the curation workflow
* Identify next steps
    * Using the [USLCI Submission Guidelines App. H Instructions for getting started](https://github.com/uslci-admin/uslci-content/blob/dev/docs/submission_handbook/04-resources/04-App-H.md), the **[Data Provider]** will create/import the datasets in OpenLCA for formatting and exporting using the FLCAC Starter Database and the latest copy of the USLCI Database downloaded from the [FLCAC Collaboration Server](https://www.lcacommons.gov) for folder structure and flow linking (as appropriate)
    * **[Data Provider]** will complete the openLCA metadata fields and contact RF or AC with questions


## Roles and expectations
### Revisit **[Data Provider]'s** priorities 
* What are **[Data Provider]'s** priorities regarding the datasets?
    * Make the datasets available to the public; replace outdated datasets?
    * The US LCI is a natural venue for US/North American data
* Do you have a desired publication timeline for the updates?
    * ASAP
    * **[Data Provider]** may have the first version ready in [xx] units time

### RF's priorities
* Make the data curation/publication process as easy as possible for **[Data Provider]** 
* Use this experience to continue to refine the USLCI digital curation workflow

## Overview of the curation workflow

### Introduction: What do we mean by _Curation_

_Digital curation involves maintaining, preserving and adding value to digital research data throughout its lifecycle.  The active management of research data reduces threats to their long-term research value and mitigates the risk of digital obsolescence.  Meanwhile, curated data in trusted digital repositories may be shared among the wider...research community. 
 As well as reducing duplication of effort in research data creation, curation enhances the long-term value of existing data by making it available for further high quality research_ [(Digital Curation Centre, 2017)][digital-curation-centre].

* By _Curation_ we mean receiving, reviewing/revising, publishing, and preserving digital data submitted for publication in the [U.S. Life Cycle Inventory Database (USLCI)][uslci].
* We call the process the _Digital Curation Workflow_ which is divided into five phases:
  1. [Pre-Screen](#pre-screen)  
  2. [Ingest](#ingest)  
  3. [Review](#review)  
  4. [Publication](#publication)  
  5. [Preservation](#preservation) 
* **[Data Provider]**'s dataset is in the _Pre-Screen_ phase but the _Review_ phase is the most labor-intensive phase.


### Guiding Principles
|  | Principle | Explanation
|:---:|:---|:---|   
| 1 | Separate public and private content | Your data will be kept in a private repo (i.e., this repo) until it is deemed ready for publication. | 
| 2 | Don't Repeat Yourself (DRY) | ISO 14040 and 14048 foster ample opportunity for data duplication and, thus, duplication of effort.  Our aim is to minimize such duplication of effort.
| 3 | Standardize and automate | Where possible we will leverage repeatable formats and automation (e.g., scripts) to minimize manual curation work. 
| 4 | Use non-volatile file formats] |  Your data will be stored in a format that is text-based and human readable.  This decreases the risk of data loss over time.
| 5 | Collaborative process |  A successful curation outcome will require the active engagement of both **[Data Provider]** and NREL
| 6 | Preserve endpoints | Your data will be preserved at the beginning and endpoints of the curation process.
| 7 | Log intermediate steps |  Intermediate curation steps will be logged (but not preserved) via GitHub's version history feature.
| 8 | Metadata matters |  We will have to work hard to '_get the metadata right_'.  Getting the metadata right decreases the chance that the _**[Data Provider's]**_ data will be misused.

* The Digital Curation Workflow
    * Is informed by a set of guiding principles.  The most relevant principles for the data provider are:
      * Use non-volatile file formats
      * Collaborative process     
      * Preserve beginning and endpoints     
      * Log intermediate steps    
      * Metadata matters    
    
### Workflow for the _Review_ phase
* The [**[Data Provider]** Repo](https://github.com/uslci-admin/curation_demo) contains:
  * The data and metadata
  * [**Issues tracker**][issues]
* The [**[Data Provider]** wiki](https://github.com/uslci-admin/curation_demo/wiki) contains: Documentation such as meeting agendas/notes
* [openLCA vx.x.x](http://www.openlca.org/download/): The software used in the curation process

### openLCA demonstration





[digital-curation-centre]: http://www.dcc.ac.uk/digital-curation/what-digital-curation    
[issues]: https://github.com/uslci-admin/curation_demo/issues   
[openlca]: http://www.openlca.org/  
[uslci]: https://uslci.lcacommons.gov/uslci/search