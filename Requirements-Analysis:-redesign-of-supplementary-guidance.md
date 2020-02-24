W3C/WAI produces accessibility standards as well as *supplementary guidance* ([list](#resources)) for those standards. This goal of this project is to redesign WAI's supplementary guidance, by making it easier to discover, navigate and apply in web projects.

## Target audience

W3C/WAI's supplementary guidance is for: 

* designers and developers who want their web products to conform to W3C/WAI's accessibility standards
* accessibility auditors (or: accessibility evaluators)

## Use cases

* As a **designer** or **developer** who is building a new feature, I want to learn about valid ways are to make my feature conform to WCAG (or UAAG, ATAG, WAI-ARIA)
* As an **accessibility auditor**, I want to verify if the way something was built is acceptable

## Goal

The goal of this redesign is to:

* make guidance easy to **discover** (via the WAI site, QuickRef, search engines and third party sites)
* make guidance easy to **understand** (once found)
* make guidance easy to **apply** (once understood)

## Approach

## Features

## Resources included {#resources}

### AG WG: Techniques, Understanding 

* **Contact**: Michael
* **Included**: Definitely
* **Currently at**: [Understanding WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/), [Techniques for WCAG 2.1](https://www.w3.org/WAI/WCAG21/Techniques/)

#### General comments

* Understanding/Techniques look like TR pages, but they are not

#### Technical details

* Each Technique / Understanding document is a well-formed (!) HTML page
* With [Ant](http://ant.apache.org/), the set of Technique / Understanding documents is transformed using [XSLT](https://www.w3.org/standards/xml/transformation)
* There is a mechanism that takes care of links from and to success criteria, it creates cross references
* [Techniques on GitHub](https://github.com/w3c/wcag/tree/master/techniques)  are organised by technologies
* [Understanding on GitHub](https://github.com/w3c/wcag/tree/master/understanding) is separated between 2 and 2.1

### COGA TF

* **Contact**: Roy, Steve
* **Included**: Maybe

### Low Vision TF 

* **Contact**: Shawn
* **Included**: Maybe

### Mobile TF

* **Contact**: Shadi, Roy
* **Included**: Maybe

### ACT TF 

* **Contact**: Shadi
* **Included**: Maybe

### Authoring Practices (?)

* **Contact**: Michael
* **Included**: Unlikely
