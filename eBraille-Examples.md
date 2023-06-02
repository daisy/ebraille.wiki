# eBraille Examples

Here is a library of examples showing how various things may be coded in the eBraille format. It is a developing archive and examples may change as the project develops.

An eBraille file consists of (at least) three parts:
* Spine or Navigation Control Centre (NCC) to link the document together
* Header and metadata information
* Formatting or Cascading Style Sheet(s)
* Document Content
*	Any graphics

This document provides examples of each of these, but does not attempt to give a full or definitive set of possibilities. Each example is intended to be a portion of a complete eBraille document, so only the part under discussion is given.

Simple and more complex examples are given, further examples are welcomed.

Unicode braille characters plus ordinary spaces are used for the braille. Except where noted, all braille is written in Uncontracted (grade 1) Unified English Braille.

# Spine or NCC

This has not yet been defined.

# Header Metadata Information

This has not yet been defined.

# Formatting Cascading Style Sheets

This has not yet been defined.

# Document Content

The document content consists of HTML-like tags and attributes with Unicode braille characters.

A standard HTML file has a `head` and a `body` element, the same basic structure is used with eBraille. All of the below examples would normally occur within the body section of the document.


## Boxed Material

to do

## Emphasized Text

to do

## Footnotes

to do

## Graphics

to do

## Headings

Tags used: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`

The heading tags set the overall document heading structure.

Note: a "header" is not classed as a "heading", see Running Page Header.

Headings are formatted in various ways in braille, and the precise detail may even vary per book, depending on how many levels of heading are needed in a particular work. The precise layout detail is set by CSS.

### Example: Basic main heading

All details of layout are left to the CSS.

\<h1\>⠠⠊⠝⠞⠗⠕⠙⠥⠉⠞⠊⠕⠝\</h1\>

### Example: Multiline heading
The below heading has some new lines in it to make it appear on multiple lines:

\<h1\>⠠⠉⠓⠁⠏⠞⠑⠗ ⠼⠛\<br/\>
⠠⠞⠓⠑ ⠠⠗⠑⠍⠁⠗⠅⠁⠃⠇⠑ ⠠⠞⠗⠥⠞⠓\<br/>
⠁⠃⠕⠥⠞ ⠠⠚⠕⠓⠝ ⠠⠎⠍⠊⠞⠓\</h1\>

### Example: A couple of different headings

Below are a few headings, one of which has special layout requirements.

\<h1\>⠠⠊⠝⠞⠗⠕⠙⠥⠉⠞⠊⠕⠝\</h1\> <br/>
\<p\>⠠⠺⠑⠇⠉⠕⠍⠑ ⠞⠕ ⠲⠲⠲\</p\> <br/>
\<h1 class="newpage"\>⠠⠃⠁⠎⠊⠉ ⠠⠕⠏⠑⠗⠁⠞⠊⠕⠝\</h1\> <br/>
\<h2 class="sidenoblankline"\>⠠⠍⠁⠊⠝ ⠠⠙⠊⠎⠏⠇⠁⠽\</h2\> <br/>
\<p\>⠠⠞⠓⠑ ⠍⠁⠊⠝ ⠎⠉⠗⠑⠑⠝ ⠎⠓⠕⠺⠎ ⠲⠲⠲\</p\> <br/>
\<h2\>⠠⠎⠞⠁⠞⠥⠎ ⠠⠇⠊⠝⠑\</h2\> <br/>
\<p\>444\</p\>

## Interactive Form Fields

to do

## Line Numbered Text

to do

## Links

to do

## Lists

to do

## New Print Page Numbers

Tags used: `span` (with specific attributes)

A new print page number may occur either within or between paragraphs.

to do

## Paragraphs

Tags used: `blockquote`, `code`, `p`, `pre`, `samp`

Specific formatting requirements such as margins, blank lines, keep together and so on are controlled with CSS attributes.

### Example: Basic paragraph

A simple "ordinary" paragraph:

\<p\>⠠⠞⠓⠑ ⠟⠥⠊⠉⠅ ⠃⠗⠕⠺⠝ ⠋⠕⠭ ⠚⠥⠍⠏⠎ ⠕⠧⠑⠗ ⠞⠓⠑ ⠇⠁⠵⠽ ⠙⠕⠛⠲\</p\>

The words of this paragraph will be wrapped to the available space.

No CSS information is given here, so the settings for indentation and blank lines come from the default settings in the style sheet.

### Example: Two kinds of paragraph

This example includes two different kinds of paragraphs. The "class" attribute in the second paragraph points to additional details given in the CSS file to change the margins. The CSS is not shown.

\<p\>⠠⠞⠓⠊⠎ ⠊⠎ ⠁⠝ ⠕⠗⠙⠊⠝⠁⠗⠽ ⠏⠁⠗⠁⠛⠗⠁⠏⠓⠲\</p\> <br/>
\<p class="display-57"\>⠠⠞⠓⠊⠎ ⠊⠎ ⠊⠝⠙⠑⠝⠞⠑⠙ ⠲⠲⠲\</p\> <br/>
\<p\>⠠⠁⠝⠕⠞⠓⠑⠗ ⠕⠗⠙⠊⠝⠁⠗⠽ ⠏⠁⠗⠁⠛⠗⠁⠏⠓⠲\</p\>

### Example: Preformatted text

The following example uses the `pre` tag for text which must appear exactly as shown: spaces and line breaks will be preserved, text will not be wrapped to the available space.

The following example is a couple of bars of music in the bar-over-bar format. The "keeptgr" class in the CSS would make sure the lines are not separated over a page break.

\<pre class="keeptgr"\>⠁ ⠨⠜⠨⠝⠫⠳   ⠺⠄⠽⠉⠵⠹⠧  ⠨⠎⠳⠰⠹ <br/>
  ⠸⠜⠐⠙⠓⠋⠓⠶ ⠑⠓⠛⠓⠙⠓⠋⠓ ⠙⠐⠊⠛⠊⠐⠙⠓⠋⠓ <br/>
\</pre\>


## Running Page Headers and Footers

to do

## Tables

Tags used: `table`, `tbody`, `td`, `tfoot`, `th`, `thead`, `tr`

The semantic description of the table (that is, what each cell contains and any associated headings) is given with the standard tags for tables.

Tables may be laid out in several ways in braille, the best method may depend on the available space. Details of the table format and relative sizes of items is defined in the style sheet. The user may also have options to reformat the table on the reading system.

### Example: Basic table

The following is a simple table showing names and scores (perhaps at a game):

\<table\> <br/>
  \<tr\> <br/>
    \<td\>⠠⠚⠕⠓⠝\</td\> <br/>
    \<td\>⠼⠃⠑\</td\> <br/>
  \</tr\> <br/>
  \<tr\> <br/>
    \<td\>⠠⠍⠁⠭\</td\> <br/>
    \<td\>#ag\</td\> <br/>
  \</tr\> <br/>
  \<tr\> <br/>
    \<td\>⠠⠞⠁⠗⠁\</td\> <br/>
    \<td\>⠼⠃⠓\</td\> <br/>
  \</tr\> <br/>
\</table\>

### Example: Table with defined headings

Add headings to the previous table:

\<table\> <br/>
  \<tr\> <br/>
    \<th\>⠠⠝⠁⠍⠑\</th\> <br/>
    \<th\>⠠⠎⠉⠕⠗⠑\</th\> <br/>
  \</tr\> <br/>
  \<tr\> <br/>
    \<td\>⠠⠚⠕⠓⠝\</td\> <br/>
    ... (as per previous example) <br/>
\</table\>

### Example: Using thead and tbody

Using a table header and body section, the table headings can remain fixed on a multiline display, or will be reiterated at the top of each embossed page.

\<table\> <br/>
  \<thead\> <br/>
    \<tr\> <br/>
      \<th\>⠠⠙⠁⠞⠑\</th\> <br/>
      \<th\>⠠⠙⠑⠎⠉⠗⠊⠏⠞⠊⠕⠝\</th\> <br/>
      \<th\>⠠⠉⠗⠑⠙⠊⠞\</th\> <br/>
      \<th\>⠠⠙⠑⠃⠊⠞\</th\> <br/>
    \</tr\> <br/>
  \</thead\> <br/>
  \<tbody\> <br/>
    \<tr\> <br/>
      \<td\>⠼⠛ ⠠⠚⠥⠝\</td\> <br/>
      \<td\>⠠⠉⠁⠎⠓ ⠺⠊⠞⠓⠙⠗⠁⠺⠁⠇\</td\> <br/>
      \<td\>\</td\> <br/>
      \<td\>⠈⠎⠼⠁⠚⠚⠲⠚⠚\</td\> <br/>
    \</tr\> <br/>
    ... (and further rows) <br/>
  \</tbody\> <br/>
\</table\>

## Text Breaks

to do

