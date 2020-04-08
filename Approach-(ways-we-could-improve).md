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


### Component 3: outdated guidance

We could remove guidance that is deemed outdated. Anecdotal evidence shows this guidance is easy to find on search engines and linked from all over the web. Keeping it up leads to confusion and likely causes less accessible code to occur in the wild.

Examples: 

* [H33: Supplementing link text with the title attribute](https://www.w3.org/WAI/WCAG21/Techniques/html/H33)
* [H45: Using longdesc](https://www.w3.org/WAI/WCAG21/Techniques/#techniques)
* [H70: Using frame elements to group blocks of repeated material](https://www.w3.org/WAI/WCAG21/Techniques/html/H70)

#### Inside EOWG/WAI-Guide scope

Items we could decide to include inside EOWG/WAI-Guide scope:

* add reporting options to Techniques/Understanding pages, similar to the [“Help improve this page“ boxes](https://www.w3.org/WAI/fundamentals/#helpimprove) we have underneath WAI website pages, to provide a low barrier method for people to suggest improvements
  * it links to our version control system (currently GitHub) so that people can do suggestions right in the code (with Pull Requests)
  * it links to our issue management system (currently also GitHub), so that people can file issues
  * it provides an email address so that people can email feedback
* add `noindex` instructions for search engines to Techniques/Understanding pages that are not latest (at the time of writing, WCAG 2.1 is latest, so the proposal would be for documents related to WCAG 2.0 to get `noindex`)
* design a warning

#### Outside EOWG/WAI-Guide scope

Improvements could include:

* decide which Techniques/Understanding pages could be considered outdated
* remove documents
* rewrite documents


<a name="scope"></a>

### Component 4: create help page that explains WAI supplementary guidance 

This would be a page that explains the kinds of guidance WAI offers, and the difference between them (differences in: normativity, creators, goals etc).

It would be a canonical explainer that we can link to from Technique and  Understanding pages, and, in the future, other pages that have WAI guidance.

It would exist as a page on the regular WAI website, to be decided.
