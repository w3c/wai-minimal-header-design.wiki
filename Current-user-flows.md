(Feedback welcome at wai-eo-editors@w3.org or as [issues in this repository](https://github.com/w3c/wai-wcag-supporting-documents-redesign/issues))

The following flows are examples of what some people may currently experience when interacting with WCAG Supporting Documents. They are grouped by the experience level of each set of users: [expert](#expert), [medium](#medium) and [beginner](#new).

(This complements the [requirements analysis](https://github.com/w3c/wai-wcag-supporting-documents-redesign/wiki/Requirements-analysis))

<a name="expert"></a>
## 1. Expert-level knowledge of WCAG

### 1.1 Use cases

* _As a_ senior developer, _I want to_ help entry-level team members understand how we comply with WCAG
* _As an_ accessibility auditor, _I want to_ verify that I have correctly determined the evaluation result for a given success criterion
* _As an_ accessibility trainer/consultant, _I want to_ send resources about accessibility conformance problems to my client's product teams
* _As an_ editor of ACT rules, _I want to_ find out how exactly a success criterion applies


### 1.2 Scenarios 

#### Sarah

* **Role**: senior developer and accessibility advocate. She coaches entry-level and mid-level developers, influences larger architectural decisions and hosts internal workshops about coding for accessibility.
* **Accessibility experience level**: expert

Sarah's team built a date picker that will be audited for WCAG 2.1 conformance. At the team meeting, there were some worries about whether the date picker would pass the audit. She knows there is a sufficient technique that shows how they have done it, she wants to look up that technique. She has QuickRef bookmarked. In the QuickRef, she filters for Sufficient Techniques and selects “Controls”. She finds “1.3.1 Info and Relationships”. There is a lot of content, even Flash techniques. She returns to the filters and turns off Flash. She finds the Technique she wants ([Technique H44](https://www.w3.org/WAI/WCAG21/Techniques/html/H44.html)). She is very comfortable with it. Now she wants to send it to her colleague, but… 

Sarah's reactions when she looks at this Technique:

- This page does not make it very clear what it page belongs to. I know this is what they call a “WCAG supporting document”, but it doesn't say it is part of the standard. Will this make enough sense to my colleague?
- I know these techniques are not required, but it does not indicate that on this page. 
- From the URL I can see it is technique “H44”, but that does not appear in the `h1` for this page, that's odd.
- Let's see, which parts of this page should my colleague read? It starts with “Important Information about Techniques” -- I'll tell him to skip that section.

<!-- 
#### How to improve

In an ideal flow, Sarah would find: 

* Clear context: it is obvious that this resource belongs to WCAG, a standard from WAI, that there are other techniques and other supporting documents. 
* Clarity on requiredness, consistently available across different Understanding and Techniques pages
* Section with “Important Information about Techniques” exists at the bottom or on a separate page. 
-->



*** 

<a name="medium"></a>

## 2. Medium-level knowledge of WCAG

### 2.1 Use cases

* _As a_ QA engineer, _I want to_ verify if what I suspect is a problem is indeed a problem according to WCAG
* _As a_ developer, _I want to_ make sure that the way I've implemented this criterion is sufficiently accessible according to WCAG
* _As a_ corporate trainer / university instructor, _I want_ my students to understand WCAG supporting materials

### 2.2 Scenarios

#### Alita

* **Role**: QA engineer. When developers have finished building a new feature, she verifies it if works as it should and files bugs when it does.
* **Accessibility experience level**: mid-level: she worked on projects that required it, and has some experience testing for it

The team is due to ship the new internal hour reporting tool in two months. The first iteration is almost done. Alita, QA engineer, has a peak into the newly built account management page. When she tries it out with keyboard, she finds that half of the controls are not in the keyboard order. Surely, there must be a WCAG problem here. She uses a search engine to find a clear explanation of the issue. Via a blog post, she ends up on [Understanding Success Criterion 2.4.7: Focus Visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html). From there, she sees [F78: Failure of Success Criterion 2.4.7 due to styling element outlines and borders in a way that removes or renders non-visible the visual focus indicator](https://www.w3.org/WAI/WCAG21/Techniques/failures/F78).

Alita's response when she looks at this Failure Technique:

- Hm, this page seems to describe what I am looking for. But I'm not sure how to apply this technique. There is a heading “Applicability”, but it does not explain how this technique should be applied _(editor's note: it explains which SCs it applies to, but this was not clear to Alita)_.
- Ooh, cool! There is a “Test” section, I should probably include this in my test plan. I'm not sure if I understand the instructions, though. What does it mean to “set focus to all focusable elements”? Wasn't this about tabbing with the keyboard? Maybe I should go back to my search engine. 

<!--
#### How to improve

- No context: it's not very clear what this page belongs to, or that it is part of the standard
- Provide a clear link that explains what a Technique of the Failure type entails
- Improve the content (_outside scope of this project_)
-->

#### Mei

* **Role**: university instructor, teaches general web development and a course specifically about accessibility standards
* **Accessibility experience level**: expert

Mei has been a web development teacher for years and has always had a large accessibility component in her courses. She wants her students to use different heuristics, including [Easy Checks](https://www.w3.org/WAI/test-evaluate/preliminary/) and [Accessibility Principles](https://www.w3.org/WAI/fundamentals/accessibility-principles/), to audit for accessibility. She has them identify the Principle, the Guideline and Success Criterion for each issue, using [How To Meet WCAG (“QuickRef”)](https://www.w3.org/WAI/WCAG21/quickref/). 

What Mei thinks when she uses QuickRef and the Techniques and Understanding documents it links out to: 

* QuickRef does not explain what Success Criteria (SCs) are, this confuses my students. Will they understand how SCs fit into WCAG and checking for accessibility?
* When my students land on an Understanding or Techniques pages from QuickRef, that page does not really explain what SCs are either.

*** 
<a name="new"></a>
## 3. New to WCAG

### 3.1 Use cases

* _As a_ developer, _I want to_ find out how to write accessible code
* _As a_ designer, _I want to_ find out how to consider accessibility when I design products
* _As a_ quality assurance engineer, _I want to_ make sure I test products for accessibility problems
* _As a_ content designer, _I want to_ find out what to take into account if I want my content to be accessible

### 3.2 Scenarios

#### Antonio

* **Role**: UI designer. He designs user interfaces and design systems.
* **Accessibility experience level**: new to accessibility

Antonio is working on an early redesign for a new project for a large bank. The requirements say the redesign has to meet accessibility standards, and his supervisor told him to be aware of color contrast. He is new to accessibility. He goes to his search engine and types “color contrast rules”. The first result is [Understanding 1.4.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html). 

Antonio's reaction as he looks at the Understanding document:

* What am I looking at? Is this a standard? What does 1.4.3 stand for? What's “SC”? I feel left out.
* OK, the info in the gray box (success criterion text) is what I was looking for. It's a little complex, I'm not sure how to apply this to my work.
* The “Intent of this Success Criterion” section is a very long text with scientific references and formulas. This is a turn off.
* _(If he made it to the bottom of the page, without giving up)_ Ah these “Related Resources” look like they might be useful, but there are a lot of them. How do I know which to use? - Under “Techniques and Failures for Success Criterion 1.4.3 - Contrast (Minimum)”, it looks like this is helpful. There’s a lot to read through, and I guess I’ll take the time to since I think it will give me the information that I need…


<!--
#### How to improve

In an ideal flow, Antonio would experience: 

- Clear context: it is obvious that this resource belongs to WCAG, a standard from WAI, that there are other techniques and other supporting documents. 
- Organised better: the page is organised with clear priorities. The most important things look most important, the less important things move to the bottom. 
- There are links to (existing) explanations for what things are on this page, so that people who are new to WCAG can find out more.
-->

Note that other existing WAI resources would be better for this scenario (and probably for most novice use cases):

- [Easy Checks, Contrast ratio ("color contrast") section](https://www.w3.org/WAI/test-evaluate/preliminary/#contrast)
- [Tips for Getting Started Designing for Web Accessibility, Provide sufficient contrast between foreground and background](https://www.w3.org/WAI/tips/designing/#provide-sufficient-contrast-between-foreground-and-background)

#### Emma 

* **Role**: mid-level developer. She builds front-end components and this is her first project where accessibility is a strong requirement
* **Accessibility experience level**: new to accessibility

Emma works at a start-up that builds software for the education sector. A large new client requires accessibility standard compliance and the team is determined to get it right. Emma is tasked with building a widget that displays test results compared across three different groups. She remembers something about tables being inaccessible, but decides to use a search engine to verify. She finds [Technique H51: Using table markup to present tabular information](https://www.w3.org/WAI/WCAG21/Techniques/html/H51).

Emma's first responses as she scrolls through the Techniques document:

* The first section says “Important Information about Techniques”, so that's probably important, let me read it. I don't understand what this means. Also, it does not help with my table problem, maybe I need to look at different parts of this page. 
* Under “Applicability” is says “Sufficient as a way to meet an unwritten technique”, what does sufficient mean here? And what is an unwritten technique? I'm confused.
* (She scrolls through the page) Hey, it does look like they are recommending to use tables… there is a code example with tables.
* Let's see what else is here. Interesting, under Resources there is some information about the relevant HTML elements. Not sure if still relevant, they are HTML 4.01 examples, but HTML 5 has been out for ages! 
* So how should I correctly write a `table`? Under tests it says I should at least use `table`, `tr`, `th` and `td`.
* Maybe I should read that description after all… It's just a bit long.

*** 

## Appendix

### Where people can land on the WAI website

* Understanding page (for WCAG 2.0, WCAG 2.1)
* Technique page (for WCAG 2.0, WCAG 2.1)
* WCAG TR document
* Tutorial
* Perspectives video 

### Other user analyses

* [WAI 2005 redesign personas](https://www.w3.org/WAI/redesign/personas)
* [ARRM Role Definition document](https://www.w3.org/WAI/EO/wiki/Role_definition_document)
* [Stakeholder Job Stories for Accessibility Guidelines | Silver Community Group](https://www.w3.org/community/silver/stakeholder-job-stories/)