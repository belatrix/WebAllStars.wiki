<!DOCTYPE html>
<html xmlns:fn="http://www.w3.org/2005/xpath-functions" xmlns:fo="http://www.w3.org/1999/XSL/Format" xmlns:dcq="http://purl.org/dc/qualifiers/1.0/" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
<head>
<title></title>
<style>
body {
	background-color: #fff;
	color: #333;
	font-family: sans-serif;
	font-size: 10pt;
	margin-right: 100px;
	margin-left: 100px;
}
h1, h2, h3, h4, h5, h6, .toc_title {
	color: #06c;
	margin-top: 2em;
	margin-bottom: 1em;
}
h2, .toc_title {
	font-weight: bold;
	font-size: 12pt;
	margin-left: -40px;
}
h3, h4, h5, h6 {
	font-size: 10pt;
	margin-left: -20px;
}
.link_button {
	float: left;
	display: none;
	background-color: #f8f8ff;
	border-color: #f0f0ff;
	border-style: solid;
	border-width: 1px;
	font-size: 75%;
	margin-top: 0px;
	margin-left: -50px;
	padding: 4px;
	border-radius: 3px;
	-webkit-border-radius: 3px;
	-moz-border-radius: 3px;
}
.showhide_button {
	float: left;
	cursor: pointer;
	border-width: 1px;
	border-style: solid;
	border-color: #ddd #aaa #aaa #ddd;
	padding: 0 3px 1px;
	margin: 0 4px 8px 0;
	border-radius: 3px;
	-webkit-border-radius: 3px;
	-moz-border-radius: 3px;
}
pre {
	font-size: 10pt;
	display: block;
	color: #060;
	background-color: #f8fff8;
	border-color: #f0fff0;
	border-style: solid;
	border-top-width: 1px;
	border-bottom-width: 1px;
	border-right-width: 1px;
	border-left-width: 5px;
	padding-left: 12px;
	padding-right: 12px;
	padding-top: 4px;
	padding-bottom: 4px;
}
pre.badcode {
	color: #c00;
	background-color: #fff8f8;
	border-color: #fff0f0;
}
code, samp, var {
	color: #060;
}
</style>
</head>
<body><div>
<h2 id="General_Formatting_Rules" name="General_Formatting_Rules">General Formatting Rules</h2>
    <div>
<h3><a name="Indentation" id="Indentation">Indentation</a></h3><span class="link_button" id="link-Indentation__button" style="display: block;" name="link-Indentation__button"><a href="?showone=Indentation#Indentation">
          link
        </a></span><span class="showhide_button" id="Indentation__button" onclick="javascript:ShowHideByName('Indentation')" name="Indentation__button">▽</span>
      <div style="display:inline;">
        Indent by 2 spaces at a time.
      </div>
      <div>
<div class="stylepoint_body" id="Indentation__body" style="display: inline;" name="Indentation__body">
        <p>
          Don’t use tabs or mix tabs and spaces for indentation.
        </p>
        <div>
<pre>&lt;ul&gt;
  &lt;li&gt;Fantastic
  &lt;li&gt;Great
&lt;/ul&gt;</pre>
</div>
        <div>
<pre>.example {
  color: blue;
}</pre>
</div>
      </div>
</div>
    </div>
    <div>
<h3><a name="Capitalization" id="Capitalization">Capitalization</a></h3><span class="link_button" id="link-Capitalization__button" style="display: block;" name="link-Capitalization__button"><a href="?showone=Capitalization#Capitalization">
          link
        </a></span><span class="showhide_button" id="Capitalization__button" onclick="javascript:ShowHideByName('Capitalization')" name="Capitalization__button">▽</span>
      <div style="display:inline;">
        Use only lowercase.
      </div>
      <div>
<div class="stylepoint_body" id="Capitalization__body" style="display: inline;" name="Capitalization__body">
        <p>
          All code has to be lowercase: This applies to HTML element names,
          attributes, attribute values (unless
          <code>text/CDATA</code>), CSS selectors, properties, and
          property values (with the exception of strings).
        </p>
        <div>
<pre class="badcode">&lt;!-- Not recommended --&gt;
&lt;A HREF="/"&gt;Home&lt;/A&gt;</pre>
</div>
        <div>
<pre>&lt;!-- Recommended --&gt;
&lt;img src="google.png" alt="Google"&gt;</pre>
</div>
        <div>
<pre class="badcode">/* Not recommended */
color: #E5E5E5;</pre>
</div>
        <div>
<pre>/* Recommended */
color: #e5e5e5;</pre>
</div>
      </div>
</div>
    </div>
    <div>
<h3><a name="Trailing_Whitespace" id="Trailing_Whitespace">Trailing Whitespace</a></h3><span class="link_button" id="link-Trailing_Whitespace__button" style="display: block;" name="link-Trailing_Whitespace__button"><a href="?showone=Trailing_Whitespace#Trailing_Whitespace">
          link
        </a></span><span class="showhide_button" id="Trailing_Whitespace__button" onclick="javascript:ShowHideByName('Trailing_Whitespace')" name="Trailing_Whitespace__button">▽</span>
      <div style="display:inline;">
        Remove trailing white spaces.
      </div>
      <div>
<div class="stylepoint_body" id="Trailing_Whitespace__body" style="display: inline;" name="Trailing_Whitespace__body">
        <p>
          Trailing white spaces are unnecessary and can complicate
          diffs.
        </p>
        <div>
<pre class="badcode">&lt;!-- Not recommended --&gt;
&lt;p&gt;What?_</pre>
</div>
        <div>
<pre>&lt;!-- Recommended --&gt;
&lt;p&gt;Yes please.</pre>
</div>
      </div>
</div>
    </div>
  </div></body>
</html>

<!DOCTYPE html>
<html xmlns:fn="http://www.w3.org/2005/xpath-functions" xmlns:fo="http://www.w3.org/1999/XSL/Format" xmlns:dcq="http://purl.org/dc/qualifiers/1.0/" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
<head>
<title></title>
<style>
body {
	background-color: #fff;
	color: #333;
	font-family: sans-serif;
	font-size: 10pt;
	margin-right: 100px;
	margin-left: 100px;
}
h1, h2, h3, h4, h5, h6, .toc_title {
	color: #06c;
	margin-top: 2em;
	margin-bottom: 1em;
}
h3, h4, h5, h6 {
	font-size: 10pt;
	margin-left: -20px;
}
.link_button {
	float: left;
	display: none;
	background-color: #f8f8ff;
	border-color: #f0f0ff;
	border-style: solid;
	border-width: 1px;
	font-size: 75%;
	margin-top: 0px;
	margin-left: -50px;
	padding: 4px;
	border-radius: 3px;
	-webkit-border-radius: 3px;
	-moz-border-radius: 3px;
}
.showhide_button {
	float: left;
	cursor: pointer;
	border-width: 1px;
	border-style: solid;
	border-color: #ddd #aaa #aaa #ddd;
	padding: 0 3px 1px;
	margin: 0 4px 8px 0;
	border-radius: 3px;
	-webkit-border-radius: 3px;
	-moz-border-radius: 3px;
}
pre {
	font-size: 10pt;
	display: block;
	color: #060;
	background-color: #f8fff8;
	border-color: #f0fff0;
	border-style: solid;
	border-top-width: 1px;
	border-bottom-width: 1px;
	border-right-width: 1px;
	border-left-width: 5px;
	padding-left: 12px;
	padding-right: 12px;
	padding-top: 4px;
	padding-bottom: 4px;
}
pre.badcode {
	color: #c00;
	background-color: #fff8f8;
	border-color: #fff0f0;
}
code, samp, var {
	color: #060;
}
</style>
</head>
<!DOCTYPE html>
<html xmlns:fn="http://www.w3.org/2005/xpath-functions" xmlns:fo="http://www.w3.org/1999/XSL/Format" xmlns:dcq="http://purl.org/dc/qualifiers/1.0/" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
<head>
<title></title>
<style>
h1, h2, h3, h4, h5, h6, .toc_title {
	color: #06c;
	margin-top: 2em;
	margin-bottom: 1em;
}
h2, .toc_title {
	font-weight: bold;
	font-size: 12pt;
	margin-left: -40px;
}
body {
	background-color: #fff;
	color: #333;
	font-family: sans-serif;
	font-size: 10pt;
	margin-right: 100px;
	margin-left: 100px;
}
</style>
</head>
<body><div><h2 id="HTML_Style_Rules" name="HTML_Style_Rules">HTML Style Rules</h2></div></body>
</html>

<body><div><div>
<h3><a name="Semantics" id="Semantics">Semantics</a></h3><span class="link_button" id="link-Semantics__button" style="display: block;" name="link-Semantics__button"><a href="?showone=Semantics#Semantics">
          link
        </a></span><span class="showhide_button" id="Semantics__button" onclick="javascript:ShowHideByName('Semantics')" name="Semantics__button">▽</span>
      <div style="display:inline;">
        Use HTML according to its purpose.
      </div>
      <div>
<div class="stylepoint_body" id="Semantics__body" style="display: inline;" name="Semantics__body">
        <p>
          Use elements (sometimes incorrectly called “tags”) for what
          they have been created for. For example, use heading
          elements for headings, <code>p</code> elements for
          paragraphs, <code>a</code> elements for anchors, etc.
        </p>
        <p>
          Using HTML according to its purpose is important for
          accessibility, reuse, and code efficiency reasons.
        </p>
        
        <div>
<pre class="badcode">&lt;!-- Not recommended --&gt;
&lt;div onclick="goToRecommendations();"&gt;All recommendations&lt;/div&gt;</pre>
</div>
        <div>
<pre>&lt;!-- Recommended --&gt;
&lt;a href="recommendations/"&gt;All recommendations&lt;/a&gt;</pre>
</div>
      </div>
</div>
    </div></div></body>
</html>
<!DOCTYPE html>
<html xmlns:fn="http://www.w3.org/2005/xpath-functions" xmlns:fo="http://www.w3.org/1999/XSL/Format" xmlns:dcq="http://purl.org/dc/qualifiers/1.0/" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
<head>
<title></title>
<style>
body {
	background-color: #fff;
	color: #333;
	font-family: sans-serif;
	font-size: 10pt;
	margin-right: 100px;
	margin-left: 100px;
}
h1, h2, h3, h4, h5, h6, .toc_title {
	color: #06c;
	margin-top: 2em;
	margin-bottom: 1em;
}
h2, .toc_title {
	font-weight: bold;
	font-size: 12pt;
	margin-left: -40px;
}
h3, h4, h5, h6 {
	font-size: 10pt;
	margin-left: -20px;
}
.link_button {
	float: left;
	display: none;
	background-color: #f8f8ff;
	border-color: #f0f0ff;
	border-style: solid;
	border-width: 1px;
	font-size: 75%;
	margin-top: 0px;
	margin-left: -50px;
	padding: 4px;
	border-radius: 3px;
	-webkit-border-radius: 3px;
	-moz-border-radius: 3px;
}
.showhide_button {
	float: left;
	cursor: pointer;
	border-width: 1px;
	border-style: solid;
	border-color: #ddd #aaa #aaa #ddd;
	padding: 0 3px 1px;
	margin: 0 4px 8px 0;
	border-radius: 3px;
	-webkit-border-radius: 3px;
	-moz-border-radius: 3px;
}
pre {
	font-size: 10pt;
	display: block;
	color: #060;
	background-color: #f8fff8;
	border-color: #f0fff0;
	border-style: solid;
	border-top-width: 1px;
	border-bottom-width: 1px;
	border-right-width: 1px;
	border-left-width: 5px;
	padding-left: 12px;
	padding-right: 12px;
	padding-top: 4px;
	padding-bottom: 4px;
}
pre.badcode {
	color: #c00;
	background-color: #fff8f8;
	border-color: #fff0f0;
}
code, samp, var {
	color: #060;
}
</style>
</head>
<body><div>
<h2 id="HTML_Formatting_Rules" name="HTML_Formatting_Rules">HTML Formatting Rules</h2>
    <div>
<h3><a name="General_Formatting" id="General_Formatting">General Formatting</a></h3><span class="link_button" id="link-General_Formatting__button" style="display: block;" name="link-General_Formatting__button"><a href="?showone=General_Formatting#General_Formatting">
          link
        </a></span><span class="showhide_button" id="General_Formatting__button" onclick="javascript:ShowHideByName('General_Formatting')" name="General_Formatting__button">▽</span>
      <div style="display:inline;">
        Use a new line for every block, list, or table element, and
        indent every such child element.
      </div>
      <div>
<div class="stylepoint_body" id="General_Formatting__body" style="display: inline;" name="General_Formatting__body">
        <p>
          Independent of the styling of an element (as CSS allows
          elements to assume a different role per <code>display</code>
          property), put every block, list, or table element on a new
          line.
        </p>
        <p>
          Also, indent them if they are child elements of a block,
          list, or table element.
        </p>
        <p>
          (If you run into issues around whitespace between list items
          it’s acceptable to put all <code>li</code> elements in one
          line. A linter is encouraged to throw a warning instead of
          an error.)
        </p>
        <div>
<pre>&lt;blockquote&gt;
  &lt;p&gt;&lt;em&gt;Space&lt;/em&gt;, the final frontier.&lt;/p&gt;
&lt;/blockquote&gt;</pre>
</div>
        <div>
<pre>&lt;ul&gt;
  &lt;li&gt;Moe
  &lt;li&gt;Larry
  &lt;li&gt;Curly
&lt;/ul&gt;</pre>
</div>
        <div>
<pre>&lt;table&gt;
  &lt;thead&gt;
    &lt;tr&gt;
      &lt;th scope="col"&gt;Income
      &lt;th scope="col"&gt;Taxes
  &lt;tbody&gt;
    &lt;tr&gt;
      &lt;td&gt;$ 5.00
      &lt;td&gt;$ 4.50
&lt;/table&gt;</pre>
</div>
      </div>
</div>
    </div>
    <div>
<h3><a name="HTML_Quotation_Marks" id="HTML_Quotation_Marks">HTML Quotation Marks</a></h3><span class="link_button" id="link-HTML_Quotation_Marks__button" style="display: block;" name="link-HTML_Quotation_Marks__button"><a href="?showone=HTML_Quotation_Marks#HTML_Quotation_Marks">
          link
        </a></span><span class="showhide_button" id="HTML_Quotation_Marks__button" onclick="javascript:ShowHideByName('HTML_Quotation_Marks')" name="HTML_Quotation_Marks__button">▽</span>
      <div style="display:inline;">
        When quoting attributes values, use double quotation marks.
      </div>
      <div>
<div class="stylepoint_body" id="HTML_Quotation_Marks__body" style="display: inline;" name="HTML_Quotation_Marks__body">
        <p>
          Use double (<code>""</code>) rather than single quotation marks
          (<code>''</code>) around attribute values.
        </p>
        <div>
<pre class="badcode">&lt;!-- Not recommended --&gt;
&lt;a class='maia-button maia-button-secondary'&gt;Sign in&lt;/a&gt;</pre>
</div>
        <div>
<pre>&lt;!-- Recommended --&gt;
&lt;a class="maia-button maia-button-secondary"&gt;Sign in&lt;/a&gt;</pre>
</div>
      </div>
</div>
    </div>
  </div></body>
</html>

<!DOCTYPE html>
<html xmlns:fn="http://www.w3.org/2005/xpath-functions" xmlns:fo="http://www.w3.org/1999/XSL/Format" xmlns:dcq="http://purl.org/dc/qualifiers/1.0/" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
<head>
<title></title>
<style>
h1, h2, h3, h4, h5, h6, .toc_title {
	color: #06c;
	margin-top: 2em;
	margin-bottom: 1em;
}
h2, .toc_title {
	font-weight: bold;
	font-size: 12pt;
	margin-left: -40px;
}
body {
	background-color: #fff;
	color: #333;
	font-family: sans-serif;
	font-size: 10pt;
	margin-right: 100px;
	margin-left: 100px;
}
</style>
</head>
<body><div><h2 id="CSS_Style_Rules" name="CSS_Style_Rules">CSS Style Rules</h2></div></body>
</html>
<div>
<h3><a name="Shorthand_Properties" id="Shorthand_Properties">Shorthand Properties</a></h3><span class="link_button" id="link-Shorthand_Properties__button" style="display: block;" name="link-Shorthand_Properties__button"><a href="?showone=Shorthand_Properties#Shorthand_Properties">
          link
        </a></span><span class="showhide_button" id="Shorthand_Properties__button" onclick="javascript:ShowHideByName('Shorthand_Properties')" name="Shorthand_Properties__button">▽</span>
      <div style="display:inline;">
        Use shorthand properties where possible.
      </div>
      <div>
<div class="stylepoint_body" id="Shorthand_Properties__body" style="display: inline;" name="Shorthand_Properties__body">
        <p>
          CSS offers a variety of <a href="https://www.w3.org/TR/CSS21/about.html#shorthand">shorthand</a>
          properties (like <code>font</code>)
          that should be used whenever possible, even in cases where
          only one value is explicitly set.
        </p>
        <p>
          Using shorthand properties is useful for code efficiency and
          understandability.
        </p>
        <div>
<pre class="badcode">/* Not recommended */
border-top-style: none;
font-family: palatino, georgia, serif;
font-size: 100%;
line-height: 1.6;
padding-bottom: 2em;
padding-left: 1em;
padding-right: 1em;
padding-top: 0;</pre>
</div>
        <div>
<pre>/* Recommended */
border-top: 0;
font: 100%/1.6 palatino, georgia, serif;
padding: 0 1em 2em;</pre>
</div>
      </div>
</div>
    </div>
### Attribute order
HTML attributes should come in this particular order for easier reading of code.
* class
* id, name
* data-*
* src, for, type, href, value
* title, alt
* aria-*, role
`Classes make for great reusable components, so they come first. Ids are more specific and should be used sparingly (e.g., for in-page bookmarks), so they come second.`