W3C/WAI produces accessibility standards as well as *supplementary guidance* ([list](#resources)) for those standards. This goal of this project is to redesign WAI's supplementary guidance, by making it easier to discover, navigate and apply in web projects.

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

## Approach: make guidance easier to find and use

### Component 1: Visually refresh existing guidance

A visual refresh aimed at two goals:

* **make guidance recognisable as WAI content**, by bringing it in line with the 2019 WAI website redesign.
* **structure information better**, by distinguishing between the main information users look for (description, examples, tests), meta information that provides context (related SCs, related techniques/understanding)

From a technical perspective, these changes would happen in code (XSLT, CSS) that is currently responsible for guidance. For Techniques and Understanding, that is the `w3c/wcag` repository on GitHub. 

We would not change how one gets to any of these documents. That is still as it is today: via search engines, via direct links, via the QuickRef and via the Techniques/Understanding TR pages.


#### Add current WAI look and feel to existing guidance, including: 

* WAI [simplified header](https://github.com/w3c/wai-website/issues/195) (not full WAI website header)
	* <small>Note: Not including the full WAI website header helps limit technical and organisational scope. Technical: including a full header would require some mechanism to automatically import the up-to-date menu navigation links from the Ruby-based project “WAI website” into the XSLT-based project “WCAG”. Organisational: it would be hard to find a logical place in WAI website hierarchy.</small>
* typography
* grid / layout
* colors

The goal of this is to increase recognisability and reduce cognitive load for users.

#### Improve information design

Clearly indicate: 

* The type of document currently viewed
* The existence of other documents and the relation (e.g. difference between Understanding and Techniques)

Suggested improvements for Technique page:

* Make “Information about techniques” a link to one page so that we don't repeat this information on each technique or move to footer.

<img width="351" alt="heading related success criteria, underneath links to success criteria styled as pills/tags" src="https://user-images.githubusercontent.com/178782/75779773-26ed2a80-5d52-11ea-803d-2e8f612b7a81.png">

_Mockup: related success criteria_

* Create visual design for related Success Criteria, so that it is a recognisable pattern across different resources
* Move related Success Criteria and related techniques to a sidebar, visually distinguish between this type of meta information and the  main technique content.
* Place content in three tabs: description, examples, tests

<img width="1301" alt="" src="https://user-images.githubusercontent.com/178782/77252689-71750f00-6c4d-11ea-93ae-af489a474d1b.png">

_Rough sketch (for illustration only): displaying content in three tabs, moving meta data to a sidebar and visually distinguish. “What are techniques?” links to a page that explain how these apply (currently the first section)._

### Component 2: Create WAI Knowledge Base (a portal of accessibility knowledge)

The (tentatively named) WAI Knowledge Base would be an interface that allows people to drill down to the accessibility guidance they need, with helpful filters and metadata. 

* A large part of this guidance is tied to a specific standard, but it should be discoverable both by **people familiar with our standards** and **those who are not**.
* Our guidance is produced by specific Working Groups and Task Forces; the presentation should ensure that **no knowledge of that organisational structure is required** to find content
* The Knowledge Base would not contain knowledge or new guidance itself, it would **only link out** to knowledge and guidance.

This may replace what currently lives in the Filter tab of the [WCAG QuickRef tool](https://www.w3.org/WAI/WCAG21/quickref/?versions=2.1&currentsidebar=%23col_customize), it can be seen as a more general W3C accessibility guidance QuickRef.

#### Filters

General filters:

- Tag
- Role (Developer, Designer, Content Editor, UX, Quality Assurance, etc). 

Standard-based filters:

- Conformance Level (A-AAA)
- Type of WCAG Technique (Sufficient, Advisory, Failure)

For example, selecting tag ‘icons’ and ‘designer’, returns: 4 Techniques, one example from the ARIA Authoring Practices, 2 COGA notes and one applicable rule from ACT-Rules. None of these are displayed in place, they are all links to wherever these sources originally exist.

#### Features

* Filters to help navigate and find the best guidance for the problem
* Holistic: it includes _all_ of our guidance (ideally all, likely some or most; see: [scope](#scope))
* Direct links to relevant resource
* Clear indication of how accurate, ready for production and required this guidance is

<img width="1310" alt="" src="https://user-images.githubusercontent.com/178782/75780118-b8f53300-5d52-11ea-99f0-e5aea8c532e2.png">

_Rough sketch (for illustration only): knowledge base with filters left and results right_


### Component 3: remove outdated guidance

We could remove guidance that is deemed outdated. Anecdotal evidence shows this guidance is easy to find on search engines and linked from all over the web. Keeping it up leads to confusion and potentially less accessible code.

If removal is not feasible, we should add `noindex` instructions for search engines. 

<a name="scope"></a>

### Component 4: create help page that explains WAI supplementary guidance 

This would be a page that explains the kinds of guidance WAI offers, and the difference between them (differences in: normativity, creators, goals etc).

It would be a canonical explainer that we can link to from Technique and  Understanding pages, and, in the future, other pages that have WAI guidance.

It would exist as a page on the regular WAI website, to be decided.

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
