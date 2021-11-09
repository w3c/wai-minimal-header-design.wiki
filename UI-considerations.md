<strong><em>Important note:</em> This page has old draft ideas. Some we are not implementing. We are in the process of documenting updated proposals.</strong>

* [User Experience](#ux)	
* [Headings](#headings)
* [Banner and Nav wording](#banner-nav)
* [About Boxes in All Pages](#about-boxes)
* [About Pages](#about-pages)
* [Individual Pages](#individual)	
* [Sidebars](#sidebars)
* [Footers](#footers)
* Archived: [Summaries](#summaries)	


*** 

## Headings

### Expand/collapse

When users want to jump around headings and choose which specific sections they want to see, and we want the page to be less overwhelming, we use expand/collapse headings. We do this on:

- Single Technique page
- Single Understanding page
- Single ACT 

### No expand/collapse

For some resources we think people will read the whole page rather than specific sections:

- Single COGA design patterns

### Others

On About Techniques page, Change Log and Acknowledgments is in expand/collapse, because it is long content that not everyone always need.

<hr>
<h2 id="ux">User Experience</h2>
<p>Background: <a href="https://github.com/w3c/wai-wcag-supporting-documents-redesign/wiki/Requirements-analysis"> Requirements Analysis for WCAG supporting documents design</a>, <a href="https://github.com/w3c/wai-wcag-supporting-documents-redesign/wiki/Current-user-flows ">current user workflows</a></p>
<p>User experience issues can be broadly categorized by users' frequency-of-use and knowledge of WCAG docs:</p>
<ol>
  <li><strong>Regular users</strong>
    <ol ol type="i">
      <li>Understand what the different docs are, that they are not required for conformance, etc.</li>
      <li>Think they understand, yet are not clear or have misunderstandings</li>
      <li>Have misunderstandings &amp;/or are not confident in their understanding</li>
    </ol>
  </li>
  <li><strong>Landing users</strong> (e.g., gets to a page from a search engine) &mdash; Some know nothing about WCAG. Some have heard of WCAG, yet few know anything about the different docs.</li>
</ol>
<p>Design note: The side bar is at the end of the reading order for screen readers, small viewports, high zoom, and large text. Therefore, important information that is needed up front should not be only in the sidebar.</p>
<p>Information note: It is very important the users know that these are informative, not normative, not required for conformance to WCAG.</p>
<p><strong>UI priorities. Those user experiences and notes lead to these UI priorities:</strong></p>
<ol>
  <li>On all pages, put brief description with important points (e.g., not required) &quot;front and center&quot; for all users. </li>
  <ul>
    <li>Include links to more info.</li>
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
<p style="background:#FFC">@@ list which SC &amp;/or T4echnique it applies to ?</p>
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
<h2 id="banner-nav">Banner and Nav wording</h2>
<p><strong>open issues:<strong></p>
<ul>
  <li>&quot;ACT Rules&quot; vs &quot;Test Rules for  WCAG 2&quot; or &quot;WCAG 2 Test Rules&quot; ? &mdash; In Techniques and Understanding, they went with &quot;Test Rules&quot;. The Rules use the 
    Accessibility Conformance Testing (ACT) Rules Format, and the TF and CG is called &quot;ACT Rules&quot;. Maybe we want to leave &quot;ACT Rules&quot; as mostly internal terminology, and use &quot;Test Rules for  WCAG 2&quot; or &quot;WCAG 2 Test Rules&quot; ? </li>
  <li>Is "All Rules" clear enough? Or do we need "List of All Rules"? Con: "List of All Supplemental Guidance" is really long.</li>
  <li>Since we have a banner, do we not need &quot;Understanding&quot; and &quot;Test Rule&quot; in the h1? For the techniques, maybe we do because we want the number in there? Or maybe just nummber not &quot;Technique&quot;? or maybe it's at the end of the heading?</li>
  <li>Instead of "Supplemental Guidance" shall the banner and nav be "Additional Guidance" or something else? </li>
</ul>
<p><strong>Straw proposal <em>pending</em> issues above:</strong></p>
<div class="widetable">
  <table border="1">
    <tbody>
      <tr>
        <th scope="col" align="left" valign="top">docs</th>
        <th scope="col" align="left">banner</th>
        <th scope="col" align="left">nav</th>
      </tr>
      <tr>
        <th rowspan="3" scope="row" align="left" valign="top">Understanding</th>
        <td valign="top">WCAG 2.0: Understanding documents</td>
        <td valign="top">All Understanding documents | About Understanding documents | All WCAG 2 Guidance</td>
      </tr>
      <tr>
        <td valign="top">WCAG 2.1: Understanding documents</td>
        <td valign="top">All Understanding documents | About Understanding documents | All WCAG 2 Guidance</td>
      </tr>
      <tr>
        <td valign="top">WCAG 2.2 Draft: Understanding documents</td>
        <td valign="top">All Understanding documents | About Understanding documents | All WCAG 2 Guidance</td>
      </tr>
      <tr>
        <th rowspan="3" scope="row" align="left" valign="top">Techniques</th>
        <td valign="top">WCAG 2.0: Techniques</td>
        <td valign="top">All Techniques | About Techniques | All WCAG 2 Guidance</td>
      </tr>
      <tr>
        <td valign="top">WCAG 2.1: Techniques<br></td>
        <td valign="top">All Techniques | About Techniques | All WCAG 2 Guidance</td>
      </tr>
      <tr>
        <td valign="top">WCAG 2.2 Draft: Techniques</td>
        <td valign="top">All Techniques | About Techniques | All WCAG 2 Guidance</td>
      </tr>
      <tr>
        <th scope="row" align="left" valign="top">COGA +others</th>
        <td valign="top">WCAG&nbsp;2: Supplemental Guidance</td>
        <td valign="top">All Supplemental Guidance | About Supplemental Guidance | All WCAG 2 Guidance</td>
      </tr>
      <tr>
        <th scope="row" align="left" valign="top">ACT Rules</th>
        <td valign="top">WCAG 2: ACT Rules</td>
        <td valign="top">All Rules | About Rules | All WCAG 2 Guidance</td>
      </tr>
    </tbody>
  </table>
</div>
<hr>
<h2 id="about-boxes">About Boxes</h2>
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
<p><strong>About Supplemental Guidance to WCAG 2</strong><br>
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


<hr>
<h2 id="about-pages">About Pages</h2>
<ul>
  <li>In summary or first paragraph, link to higher level All WCAG 2 Guidance</li>
  <li>...</li>
</ul>
<hr>
<h2 id="individual">Individual Pages</h2>
<ul>
  <li>Include Page Content box, like on WAI pages.</li>
</ul>
<hr>
<h2 id="sidebars">Sidebars</h2>
<p>Design note: The side bar is at the end of the reading order for screen readers, small viewports, high zoom, and large text. Therefore, important information that is needed up front should not be only in the sidebar.</p>
<p style="background:#FFC">@@ content for each to-be-defined</p>
<hr>
<h2 id="footers">Footers</h2>
<h3>ACT Rules:</h3>
<p><strong>Date:</strong> This  Rule was  updated 00 Month 2021. First published Month 2021.</p>
<p><strong>Authors:</strong> Name One, Name Two, Name Three, Name Four, Name Five. <strong>Contributors:</strong> Name Six and <a href="https://www.w3.org/community/act-r/participants">ACT Rules CG participants</a>.</p>
<p>This Rule was developed by the <a href="https://www.w3.org/community/act-r/">ACT Rules Community Group (CG)</a> as part of the <a href="WAI-Tools">WAI-Tools project</a>, co-funded by the European Commission. The user interface was developed by Wilco Fiers and Hidde de Vries as part of the <a href="https://www.w3.org/WAI/about/projects/wai-coop/">WAI-CooP project</a>, co-funded by the European Commission.</p>
<h3>WCAG Techniques and Understanding:</h3>
<p><strong>Date:</strong> Updated 00 Month 2021. First published Month 2021.</p>
<p><strong>Developed by <a href="https://www.w3.org/groups/wg/ag/participants">Accessibility Guidelines Working Group (AG WG) Participants</a></strong> (Co-Chairs: Alastair Campbell, Charles Adams, Rachael Bradley Montgomery. W3C Staff Contact: Michael Cooper).</p>
<p>The content was developed as part of the <a href="https://www.w3.org/WAI/about/projects/#us">WAI-Core projects</a> funded by U.S. Federal funds. The user interface was developed by Hidde de Vries with contributions from Shadi Abou-Zahra and Shawn Lawton Henry, as part of the <a href="https://www.w3.org/WAI/about/projects/wai-guide/">WAI-Guide project</a>, co-funded by the European Commission.</p>

<h3>Supplemental Guidance:</h3>
<p><strong>Date:</strong> Updated November 2021. First published November 2021.</p>
<p>The Design Guide content is automatically generated from the W3C note <a href="https://www.w3.org/TR/coga-usable/">Making Content Usable for People with Cognitive and Learning Disabilities</a>. The user interface was developed by Steve Lee and Hidde de Vries, as part of the <a href="https://www.w3.org/WAI/about/projects/wai-guide/">WAI-Guide project</a>, co-funded by the European Commission.</p>

<h3>ARIA APG:</h3>
<p>...</p>
<h3>Listings (Eval Tools, Authoring Tools, Courses, Policies):</h3>
<p><em>below is incomplete draft</em></p>
@@
<p><strong>Date:</strong> @@ Information on specific evaluation tools is updated frequently, as we receive it. In the "Detailed Information" for each tool, there is an "Information updated:" date. This user interface was updated in March 2016. The list was first published in March 2006.</p>
<p><strong>Editors:</strong> @@name, @@name. <strong>Contributors:</strong> @@name, @@name, and <a href="https://www.w3.org/groups/wg/@@wg/participants">participants of the @@WG</a>.</p>
<p>Developed by the @@ Working Group (<a href="http://www.w3.org/WAI/@@/">@@WG</a>). Developed as part of the <a href="https://www.w3.org/WAI/@@/">WAI-@@ project</a>, @@co-funded by the European Commission.</p>
@@
<h3>Standard Template (for reference):</h3>
<p><strong>Date:</strong> Updated @@ Month 2021. First published Month 20@@. <a href="@@">Changelog</a>.</p>
<p><strong>Editors:</strong> @@name, @@name. <strong>Contributors:</strong> @@name, @@name, and <a href="https://www.w3.org/groups/wg/@@wg/participants">participants of the @@WG</a>. <a href="">Acknowledgements</a> lists contributors and credits.</p>
<p>Developed by the @@ Working Group (<a href="http://www.w3.org/WAI/@@/">@@WG</a>). Developed as part of the <a href="https://www.w3.org/WAI/@@/">WAI-@@ project</a>, @@co-funded by the European Commission.</p>
<hr>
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
