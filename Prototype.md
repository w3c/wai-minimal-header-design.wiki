## 15  July Prototype

In this prototype, we're addressing a number of the identified user needs (see [Requirements Analysis](https://github.com/w3c/wai-wcag-supporting-documents-redesign/wiki/Requirements-analysis)).

Original Technique H48: https://www.w3.org/WAI/WCAG21/Techniques/html/H48

Proposal redesigned Technique H48: https://w3c.github.io/wai-wcag-supporting-documents-redesign/2020-07-15-prototype.html

Below is a list of changes, organised by how we think it can help users, from a user's perspective.

### When I land on a Technique, I want to know where I am, get context

* Added [WAI 'simple' header](https://wai-website-theme.netlify.app/components/tool-header/), to reassure user they are on a W3C page, on a WAI page
* Used “WCAG Techniques” as header, to reassure user they arrived in the Techniques section of WCAG. This would stay the same across all techniques, so that it can easily be ignored by those who know where they are.
* Added link 'All Techniques', to reiterate this is one of many Techniques
* Added link 'All supporting documents', to reiterate Techniques are one of many supporting documents (not sure if useful?)
* Added link 'About Techniques', this would be a page that explains what a technique is.

### I want the page to be consistent with other WAI pages

* Uses WAI stylesheet, typeface, colors, grid, header and footer

### I want to clearly know whether this is normative/required guidance

* Created sidebar that displays 'Type of techinque', with 'not required' explicitly stated and a tooltip that explains that Techniques can be sufficient or failure

### I want this to be easy to understand 

* Separated information between essential and non essential, moved non essential to sidebar
* Main content now only offers the sections most important to people who need to apply this guidance: Description, Examples, Tests
* Moved “Important Information about Techniques” section to bottom (Flesch–Kincaid score 19, 'very difficult to read, best understood by university graduates'). If the gist of this is “this is just one way, not _the_ way”, we might be able to state that differently ('not required' helps? The 'About Techniques' page could too?)
* Added tooltips to explain “WCAG jargon” (like 'normative', 'Technique') to people new to it, while avoiding overexplaining to people who are already in the know. Hovering/clicking would open 1 sentence explanation.

### I want this to be easy to apply

* Added syntax highlighting to code

