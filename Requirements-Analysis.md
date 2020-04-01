W3C/WAI produces accessibility standards as well as *supplementary guidance* ([list](#resources)) for those standards. This goal of this project is to redesign WAI's supplementary guidance, by making it easier to discover, navigate and apply in web projects.

## Goal

W3C/WAI has a wealth of guidance on how to make the web accessible by applying our standards. But we could improve how it is exposed:

* **findability**: content is in different places, like Techniques in `/WAI/WCAG21/Techniques`, Tutorials in `/WAI/Tutorials`, one has to know that and where they exist. One system that links out to these places could mitigate this.
* **recognisability**: all types of guidance have different lay-outs, ideally it should be more obvious that they are part of one mission:  make the web accessible (and guide people who want/have to do that). A shared header and stylesheet (at least: typography, colors and grid) can help with that.
* **indication of accuracy**: we have very new guidance, very old guidance, and a lot in between. Indicating accuracy or age of content should help. 
* **indication of ready for production**: we have some technical guidance that explains how to use a technology, but leaves browser support / known browser bugs out of scope (see [aria-practices/issue-353#comment-368091861](https://github.com/w3c/aria-practices/issues/353#issuecomment-368091861), also the [aria-at](https://github.com/w3c/aria-at) project). Developers may implement patterns that won't work well (now). Not our fault, _clearer labeling_ and _compatibility info_ could avoid potential inaccessibility (maybe complemented with “Tell AT vendor about this bug” button)
* **indication of requiredness**: a lot of our guidance is _a_ way to approach a problem, not the only way. Clear 

The goal of this redesign project is to:

* make guidance easy to **discover** (via the WAI site, QuickRef, search engines and third party sites)
* make guidance easy to **understand** (once found)
* make guidance easy to **apply** (once understood)
	* includes: understand if it can/should be used today, is well-supported by assistive technologies


## Audience

### Use cases

* A **designer** or **developer** who is building a new feature, wants to learn valid ways to build their feature conform to WCAG (or UAAG, ATAG, WAI-ARIA)
* A **Quality Assurance engineer** who needs to approve the implementation of a new feature and wants to find a definitive source and intent
* A **content strategist** wants to assess whether the content in a new feature has accessibility implications
* An **accessibility auditor** wants to verify if something was built conform the standard

### Target audience

W3C/WAI's supplementary guidance is for two major groups: 

* Primary: People who want the web products they work on to conform to W3C/WAI's accessibility standards (including designers, developers, content creators, quality assurance testers). Could be accessibility champions, could be team members looking for minimum conformance.
* Secondary: Educators and auditors

It is for them to learn how to get the implementation details right (i.e. not including getting the process, organisational structure and politics right).





## Scope

### Which resources?

#### For component 1 (redesign of techniques and understanding)

- Understanding
- Techniques (including "Sufficient", "Advisory", and "Failure")

#### For component 2 (the portal idea)

Combing more difference pieces of guidance makes the “one portal” idea more useful, but also harder to execute.

##### Core set
- Understanding
- Techniques (including "Sufficient", "Advisory", and "Failure")

##### Likely add-ons (have very similar approach to the above)
- CoGa design principles
- Low Vision practices
- ACT Rules

##### Possible add-ons (have a slightly different approach)
- ARIA Authoring Practices

##### Maybe add-ons (have a completely different approach)
- WAI Tutorials (including AV Media)
- Getting Started Tips
- Easy Checks

#### For component 3: remove outdated guidance

- Understanding
- Techniques (including "Sufficient", "Advisory", and "Failure")


### What's excluded?

Explicitly not included in this proposal are: 

* improving the content of actual guidance


<a name="resources"></a>

## Resources that could be included

### AG WG: Technique, Understanding, Failure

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
* **Included**: Maybe

#### General comments

* [aria-at](https://github.com/w3c/aria-at) may result to have compat info for authoring practices
