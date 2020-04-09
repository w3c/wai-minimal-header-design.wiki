## Summary

Problems most users encounter:

* hard to understand the context of Techniques/Undestanding pages
* lack of organisation of Techniques/Undestanding pages

## Current and ideal flows

The following flows are examples of what some people may currently experience when interacting with WCAG Supporting Documents.

### Antonio

* **Role**: UI designer. He designs user interfaces and design systems.
* **Accessibility experience level**: new to accessibility

Antonio, user interface designer, works on early redesign for a new project for a large bank. The requirements say the redesign has to meet accessibility standards, her supervisor told him to be aware of color contrast. He is new to accessibility. He goes to his search engine and types “color contrast rules”. The first result is [Understanding 1.4.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html). 

#### Issues he might have

- No context: what am I looking at? Is this a standard, what does 1.4.3 stand for? What's SC?
- Intent is a very long text with scientific references and formulas
- If I made it to the bottom of the page, there is related resources with contrast checkers
- There is a lot of text under sufficient and failures, not sure what it means

<!--
#### How to improve

In an ideal flow, Antonio would experience: 

- Clear context: it is obvious that this resource belongs to WCAG, a standard from WAI, that there are other techniques and other supporting documents. 
- Organised better: the page is organised with clear priorities. The most important things look most important, the less important things move to the bottom. 
- There are links to (existing) explanations for what things are on this page, so that people who are new to WCAG can find out more.
-->

#### Resources that may have helped better

- [color section in Easy Checks](https://www.w3.org/WAI/test-evaluate/preliminary/#contrast)
- [WAI tip about color](https://www.w3.org/WAI/tips/designing/#provide-sufficient-contrast-between-foreground-and-background)


***

### Sarah

* **Role**: senior developer and accessibility advocate. She coaches junior and medior developers, influences larger architectural decisions and hosts internal workshops about accessibility awareness.
* **Accessibility experience level**: expert


Sarah, senior developer and accessibility advocate, built a date picker that was audited for WCAG 2.1 conformance. She knows there is a sufficient technique that shows how she has done it, she wants to look up that technique. She has QuickRef bookmarked. In the QuickRef, she filters for Sufficient Techniques and selects “Controls”. She finds “1.3.1 Info and Relationships”. There is a lot of content, even Flash techniques. She returns to the filters and turns off Flash. She finds the Technique she wants ([Technique H44](https://www.w3.org/WAI/WCAG21/Techniques/html/H44.html)). She is very comfortable with it. Now she wants to send it to her colleague, but… 

#### Issues she might have 

- No context: it's not very clear what this page belongs to, or that it is part of the standard
- Not clear that techniques aren't required
- Not clear if it is advisory or not
- “H44” is not in the `h1` for this page
- “Important Information about Techniques” section is confusing

<!-- 
#### How to improve

In an ideal flow, Sarah would find: 

- Clear context: it is obvious that this resource belongs to WCAG, a standard from WAI, that there are other techniques and other supporting documents. 
- Clarity on requiredness, consistently available across different Understanding and Techniques pages
- Section with “Important Information about Techniques” exists at the bottom or on a separate page. 
-->

*** 

### Alita

* **Role**: QA engineer. When developers have finished building a new feature, she verifies it if works as it should and files bugs when it does.
* **Accessibility experience level**: medior: she worked on projects that required it, and has some experience testing for it

The team is due to ship the new internal hour reporting tool in two months. The first iteration is almost done. Alita, QA engineer, has a peak into the newly built account management page. When she tries it out with keyboard, she finds that half of the controls are not in the keyboard order. Surely, there must be a WCAG problem here. She uses a search engine to find a clear explanation of the issue. Via a blog post, she ends up on [Understanding Success Criterion 2.4.7: Focus Visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html). From there, she sees [F78: Failure of Success Criterion 2.4.7 due to styling element outlines and borders in a way that removes or renders non-visible the visual focus indicator](https://www.w3.org/WAI/WCAG21/Techniques/failures/F78).

#### Issues she might have

- Applicability: it is unclear what this page is part of and whether it is normative. There is a heading “Applicability”, but it does not explain how this technique should be applied (editor's note: it explains which SCs it applies to, but this was not clear to Alita).
- Test unclear: she's not sure what it means to “set focus to all focusable elements”, wasn't this about tabbing with the keyboard? 
<!--
#### How to improve

- No context: it's not very clear what this page belongs to, or that it is part of the standard
- Provide a clear link that explains what a Technique of the Failure type entails
- Improve the content (_outside scope of this project_)
-->
***


## Where people can land on the WAI website

- Understanding page (for WCAG 2.0, WCAG 2.1)
- Technique page (for WCAG 2.0, WCAG 2.1)
- WCAG TR document
- Tutorial
- Perspectives video 