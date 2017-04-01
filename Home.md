<div class="wikidoc">
<h2>Project Description</h2>
<p>SPEasyForms is a tool for customizing SharePoint new, edit and display forms through a list settings page. No code is required. Just deploy the solution, go to a list settings page, and configure things like tabs and conditional field visibility through
 a drag and drop GUI tool.<br>
<br>
SPEasyForms is designed as a No Code Sandboxed Solution (NCSS) with a site collection feature. To install SPEasyForms:</p>
<ul>
<li>Upload the SPEasyForms.wsp file to the solutions gallery and activate it </li><li>Activate the SPEasyForms site collection feature (if it didn't activate automatically, but it probably did)
</li></ul>
<p><br>
Once the feature is activated, the SPEasyForms icon will appear on the list ribbon. Clicking on the icon will open the SPEasyForms interface. All columns on the form will show in the Default Container. To customize the new, edit and display forms:</p>
<ul>
<li>Click on the SPEasyForms icon on the list or library ribbon </li><li>Click on the <strong>Add Container</strong> button </li><li>Select the type of container to be added (Accordion, Tab, Columns) </li><li>Drag and drop columns from the Default container onto the new container </li><li>Add any number of additional containers as desired </li><li>The containers themselves may be rearranged using drag and drop </li><li>SharePoint columns can be dragged from any container to any other container </li><li>Optionally configure field visibility or adapters using the small icon buttons next to fields
</li><li>Be sure to click on the Save button when you are finished </li></ul>
<p><br>
The drag and drop activity takes place on the container representation on the left side of the screen rather than the visual representation on the right.<br>
<br>
</div><div class="ClearBoth"></div><h3>End User Documentation v2015.01</h3>
<ul>
<li><strong><a href="https://speasyforms.codeplex.com/wikipage?title=Quick%20Start%20v2015.01">Quick Start v2015.01</a></strong> - intended to get you up and running quickly, or as a teaser if you haven't downloaded it yet, this is a fairly short document (about
 15 pages, mostly pictures and step-by-step instructions for common functionality).&nbsp;
</li><li><strong><font color="#2e8bcc"><a href="https://speasyforms.codeplex.com/wikipage?title=SPEasyForms%20User%20Manual%20v2015.01">SPEasyForms User Manual v2015.01</a></font> &ndash;
</strong>more than 40 pages, but it explains (hopefully in detail) all of the functionality available in the current release. This document is also in the sandbox solution and available as a help file from the SPEasyForms settings page.
</li><li><strong><a title="Installing SPEasyForms in Farms Where Sandbox Solutions are not an Option" href="https://speasyforms.com/2017/02/07/installing-speasyforms-in-farms-where-sandbox-solutions-are-not-an-option/">Installing SPEasyForms in Farms Where Sandbox
 Solutions are not an Option</a></strong>&nbsp;- SPEasyForms is normally installed as a sandbox solution, but it really isn't dependent on the sandbox.&nbsp; If sandbox solutions are not enabled in your environment, these instructions will tell you how to install
 it manually (and not that manually either, I do most of the work for you in a javascript page).
</li></ul>
<h3>End User Videos v2014.01</h3>
<div>
<p>These four roughly 10 minute videos comprise a video version of the user manual for SPEasyForms. They are mostly still relevant to v2015.01.beta, but configuring layouts has changed quite a bit with the introduction of nested containers.</p>
</div>
<ul>
<li><strong><a title="SPEasyForms Introduction and Installation" href="http://speasyforms.com/2015/04/15/speasyforms-introduction-and-installation-video/" target="_blank">SPEasyForms Introduction and Installation</a></strong> - A brief introduction to SPEasyForms,
 and installation instructions. </li><li><strong><a title="Configuring the Layout of SharePoint Forms with SPEasyForms" href="http://speasyforms.com/2015/04/16/configuring-the-layout-of-sharepoint-forms-with-speasyforms/" target="_blank" rel="bookmark">Configuring the Layout of SharePoint Forms
 with SPEasyForms</a> - </strong>Explains how to rearrange OOTB forms into multiple columns, tabs, accordions, and more.
</li><li><strong><a href="http://speasyforms.com/2015/04/17/conditional-visibility-in-speasyforms/" rel="bookmark">Conditional Visibility in SPEasyForms</a></strong> -
<strong>Note: It is important to recognize that field visibility is not a security mechanism. No front-end only solution can be appropriately applied to hard security requirements. It can be useful in applying business rules.&nbsp;
</strong>With that said, this video will show you how to use SPEasyForms to make fields read-only or hidden in SharePoint forms based on various conditions.
</li><li><strong><a href="http://speasyforms.com/2015/05/08/configuring-field-adapters-with-speasyforms/">Configuring Field Adapters with SPEasyForms</a></strong> - This video covers how to configure the behavior of fields in SharePoint forms using SPEasyForms,
 for instance you can configure autocomplete or cascading lookups </li></ul>
<h3>Developer Documentation v2014.01</h3>
<p>These are somewhat dated. Nested containers required a significant redesign, so these are not accurate for the most recent release.</p>
<ul>
<li><strong><a href="http://speasyforms.com/2014/12/31/why-is-my-form-so-jumpy/" target="_blank"><font color="#2e8bcc">Why is My Form So Jumpy?</font></a></strong> - as in why does it look just like an OOTB form for several seconds, then all of the sudden it
 is redrawn with tabs, and hidden fields, and all of the stuff I configured SPEasyForms to do? This annoys me! my users! my boss! how do I fix it?
</li><li><a href="http://speasyforms.com/2014/12/31/anatomy-of-a-no-code-sandbox-solution/" target="_blank"><strong>Anotomy of a No Code Sandbox Solution</strong></a> &ndash; a boring post about deployment artifacts and manually packaging a No Code Sandbox Solution.
 If you already know how to do this, you can safely skip this post and the only thing you need to know is that to avoid timing issues you&rsquo;re plug-in code should be loaded as a ScriptLink with a sequence number between 57400 and 57700, so it is loaded
 after SPEasyForms is loaded but before SPEasyForms is initialized. </li><li><a href="http://speasyforms.com/2015/01/03/first-speasyforms-plug-in-defaulttocurrentuseradapter/" target="_blank"><strong>First SPEasyForms Plug-in, DefaultToCurrentUserAdapter</strong></a> &ndash; a post that describes the basics of the JavaScript needed
 to insert a Field Control Adapter plug-in into SPEasyForms. The adapter described can be applied to user fields and defaults them to the currently logged in user. A deployable WSP is available in Downloads to deploy this plug-in to you SharePoint site collection.
 At some point in the future I&rsquo;ll roll this functionality back into the main project and do another major release.
</li><li><a href="http://speasyforms.com/2015/01/04/extending-speasyforms-visibility-rules/" target="_blank"><strong>Extending SPEasyForms Visibility Rules</strong></a> &ndash; describes how to make a plug-in that extends the visibility rules engine with comparison
 operators like greater than, greater than or equal, etc. and state handlers like conditionally highlighting a field in various colors.
</li><li><a href="http://speasyforms.com/2015/01/15/initializing-field-values-through-request-parameters-using-speasyforms/" target="_blank"><strong>Initializing Field Values through Request Parameters using SPEasyForms</strong></a> &ndash; explains how to pass
 request parameters to a form to initialize the values for different SPFieldTypes.
</li></ul>
</div><div class="ClearBoth"></div>