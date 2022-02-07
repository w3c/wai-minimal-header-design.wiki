* [User Experience](#ux)	
* [About Pages](#about-pages)
* [Individual Pages](#individual)	
* Archived: [Summaries](#summaries)
    <hr>
<h2 id="ux">User Experience</h2>
<p>Background: <a href="https://github.com/w3c/wai-wcag-supporting-documents-redesign/wiki/Requirements-analysis"> Requirements Analysis for WCAG supporting documents design</a>, <a href="https://github.com/w3c/wai-wcag-supporting-documents-redesign/wiki/Current-user-flows ">current user workflows</a></p>
<p>User experience issues can be broadly categorized by users' frequency-of-use and knowledge of WCAG docs:</p>
<ol>
  <li><strong>Regular users</strong>
    <ol ol type="i">
      <li>Some understand what the different docs are, that they are not required for conformance, etc.</li>
      <li>Some think they understand, yet are not clear or have misunderstandings</li>
      <li>Some have misunderstandings &amp;/or are not confident in their understanding</li>
    </ol>
  </li>
  <li><strong>Landing users</strong> (e.g., gets to a page from a search engine) &mdash; Some know nothing about WCAG. Some have heard of WCAG, yet few know anything about the different docs.</li>
</ol>
<p>Design note on sidebar: If sidebar near top of DOM, limit amount of clutter or repetative info in it. If at end of DOM (thus end of the reading order for screen readers, small viewports, high zoom, and large text),  important information that is needed up front cannot be only in the sidebar.</p>
<p>Information note: It is very important the users know that these are informative, not normative, not required for conformance to WCAG.</p>
<p><strong>UI priorities. Those user experiences and notes lead to these UI priorities:</strong></p>
<ol>
  <li>On all pages:</li>
  <ul>
    <li>Include not required to meet WCAG, very clear near the top.</li>
    <li>Include links to more info near the top.</li>
    <li>Make it easy for regular users to &quot;mask out&quot; and don't include info there that regular users need to see (because they will mask it out).</li>
  </ul>
</ol>
<h3>WCAG Techniques &amp; Understanding WCAG</h3>
<p>How users can get where:</p>
<ul>
  <li>In WCAG itself, for each SC, the first link is to Understanding, the second is to How to Meet (quickref).</li>
  <li>In Understanding docs, Techniques are listed by sufficient, advisory, failures.</li>
  <li>In the QuickRef, there is a link to Understanding, and expand to show Techniques links.</li>
  <li>Search engines give links to Understanding and Techniques. Not usually to WCAG directly or to the quickref (unless search terms specific to those)?</li>
</ul>
<p>Range of experiences:</p>
<ul>
  <li>Most regular users will use the QuickRef as their primary way around, and jump in and out of the Understanding docs and the Techniques.</li>
  <li>Some people will occasionally dive into a single topic (from WCAG itself, from search engine, etc.) &mdash; reading the Understanding doc and several of its Techniques.</li>
  <li>Walking the docs (that is, going from one to the next)
    <ul>
      <li>Understanding docs &mdash; rare yet happens, so supported non-intrusively (&quot;next&quot; at bottom of page, not top)</li>
      <li>Techniques &mdash; not known and thus not supported </li>
    </ul>
  </li>
</ul>
<p>Examples from <a href="https://github.com/w3c/wai-wcag-supporting-documents-redesign/wiki/Current-user-flows">Current user flows</a>:</p>
<ul>
  <li>Expert user looking for a specific technique that she remembers. Goes to QuickRef, filters, and finds link to the technique.</li>
  <li>QA person uses search engine, gets to Understanding, then Technique.</li>
  <li>Newbie searches for &quot;color contrast rules&quot; and gets to Understanding.</li>
  <li>Newbie searches for info on table accessibility and gets to a Technique.</li>
</ul>
<p>More specific user journey example: Jan knows WCAG fairly well as Jan does accessibility audits of their organizations main websites annually. Jan has bookmarked the WCAG-EM Report Tool and the Quick Ref. When Jan is doing an audit, Jan frequently needs to check the Understanding docs and some Techniques. Common workflow:</p>
<ol>
  <li>From the Report Tool or Quick Ref, go to an Understanding doc.</li>
  <li>Skim some sections and read carefully other sections.</li>
  <li>Go to a Technique.</li>
  <li>Go back to the Understanding doc.</li>
  <li>Go to another Technique.</li>
  <li>Go back to the Understanding doc.</li>
</ol>
<h3> ACT Rules</h3>
<p>Users:</p>
<ul>
  <li>Target users is  limited &mdash; mostly eval tool developers and test methodology developers.</li>
  <li>Occasionally others might look at these, e.g., when debating the finer points of conformance to a specific success criteria.</li>
  <li>People may land on a Rule (from search engine), when  they would be better served by a Technique &amp;/or Understanding doc.</li>
  <li>Most people will probably get to an individual Rule from an Understanding doc or Technique. Common user journey is similar to Jan above: From Understanding, to a Rule, back to Understanding, to another Rule, back to Understanding.</li>
  <li>Seldom will users walk through the Rules.</li>
</ul>
<h3> Supplemental Guidance</h3>
<p>Users:</p>
<ul>
  <li>Users will get to these from: ...</li>
  <li>Some users may walk the guidance.</li>
  <li>...</li>
</ul>
<h3>ARIA APG</h3>
<p>...</p>
<hr>
<h2 id="banner-nav">About</h2>
<h3>“All” Pages</h3>
<p>Based on the parameters under User Experiences #ux, the following boxes are at the top of the &quot;All&quot; list pages. They use the design component that is used for summaries on WAI pages.</p>
<p><strong>About Techniques</strong><br>
  WCAG Techniques provide specific guidance on how to create accessible web content. They are primarily for developers, designers, and testers. Most techniques apply to a specific WCAG success criteria and technology (such as CSS).<br>
  Techniques are  not required to meet the WCAG standard. They are &quot;informative&quot;, and not part of the WCAG standard. To learn more, see: Web Content Accessibility Guidesline (WCAG) Overview, All WCAG 2 Guidance, About Techniques.</p>
<p><strong>About the Understanding WCAG Docuemnts</strong><br>
  The Understanding WCAG documents are for  people who want to understand the guidelines and success criteria more thoroughly. They are &quot;informative&quot;, and not part of the WCAG standard. To learn more, see: Web Content Accessibility Guidesline (WCAG) Overview, All WCAG 2 Guidance, About Understanding WCAG.</p>
<p><strong>About the [ ACT Rules for WCAG 2 | WCAG Test Rules]</strong><br>
  [ ACT Rules for WCAG 2 | WCAG Test Rules] describe ways to test conformance to WCAG success criteria. They are &quot;informative&quot;, and not part of the WCAG standard. They are primarily for developers of evaluation tools and  test methodologies.<br>
  Others may find more relevant guidance in Understand WCAG and WCAG Techniques. To learn more, see: Web Content Accessibility Guidesline (WCAG) Overview, All WCAG 2 Guidance, About [ ACT Rules for WCAG 2 | WCAG Test Rules].</p>
<p><strong>About Supplemental Guidance to WCAG 2</strong><br>
  Supplemental Guidance goes beyond the requirements of the WCAG standard. It is not required for conformance to WCAG. However, following this guidance will increase accessibility for people with cognitive and learning disabilities, and people with low vision. To learn more, see: About Supplemental Guidance.</p>
<p><strong>ARIA APG</strong><br>
  ...</p>
<h3>Individual Pages</h3>
<p>On individual pages, these boxes contain the most important “meta” information about the page. Note: some documents have technical limitations due to which we can not get all important meta data, eg type of technique on technique pages.</p>

#### Individual Technique pages

Box lists which success criterion it relates to and how, plus any conditions.

Examples:

* when used with: “This Technique is **Sufficient** to meet 1.2: Time-based Media when used with G87: Providing closed captions.”
* Advisory for: “This Technique is **Advisory** for 3.1: Readable.“
* Sufficient for two: “This Technique is **Sufficient** to meet 1.1: Text Alternatives and **Sufficient** to meet 2.4: Navigable “
* Failure of: “This Technique is a **Failure** of 1.1.1: Non Text Content.”
<h2>Archived Info</h2>
<h3 id="summaries">Summaries</h3>
<p><strong><em>straw proposal:</em></strong></p>
<p>Summaries are short, high-level descriptions of a page or set of pages.</p>
<h4>Summary on “All” page</h4>
<p>User questions to answer:</p>
<ul>
  <li>What is this set of documents?</li>
  <li>Where do I find out more about this type of document?</li>
  <li>Where do I find out more about all types of documents?</li>
</ul>
<h4>Summary on individual pages</h4>
<p>User questions to answer:</p>
<ul>
  <li>What type of document am I looking at?</li>
  <li>How does it relate to WCAG?</li>
  <li>Is it required? (?)
</ul>
