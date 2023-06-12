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

See [issue 73](../../issues/73)

to do

## Emphasized Text

See [issue 72](../../issues/72)

to do

## Footnotes

to do

## Graphics

to do

## Headings

Tags used: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`

See [issue 66](../../issues/66)

The heading tags set the overall document heading structure.

Note: a "header" is not classed as a "heading", see Running Page Header.

Headings are formatted in various ways in braille, and the precise detail may even vary per book, depending on how many levels of heading are needed in a particular work. The precise layout detail is set by CSS.

**Note:** the names of CSS classes are for illustration only.

### Example: Basic main heading

All details of layout are left to the CSS.
```
<h1>⠠⠊⠝⠞⠗⠕⠙⠥⠉⠞⠊⠕⠝</h1>
```

### Example: Multiline heading
The below heading has some new lines in it to make it appear on multiple lines:

```
<h1>⠠⠉⠓⠁⠏⠞⠑⠗ ⠼⠛<br/>
⠠⠞⠓⠑ ⠠⠗⠑⠍⠁⠗⠅⠁⠃⠇⠑ ⠠⠞⠗⠥⠞⠓<br/>
⠁⠃⠕⠥⠞ ⠠⠚⠕⠓⠝ ⠠⠎⠍⠊⠞⠓</h1>
```

### Example: A couple of different headings

Below are a few headings, one of which has special layout requirements.

```
<h1>⠠⠊⠝⠞⠗⠕⠙⠥⠉⠞⠊⠕⠝</h1>
<p>⠠⠺⠑⠇⠉⠕⠍⠑ ⠞⠕ ⠲⠲⠲</p>
<h1 class="newpage">⠠⠃⠁⠎⠊⠉ ⠠⠕⠏⠑⠗⠁⠞⠊⠕⠝</h1>
<h2 class="sidenoblankline">⠠⠍⠁⠊⠝ ⠠⠙⠊⠎⠏⠇⠁⠽</h2>
<p>⠠⠞⠓⠑ ⠍⠁⠊⠝ ⠎⠉⠗⠑⠑⠝ ⠎⠓⠕⠺⠎ ⠲⠲⠲</p>
<h2>⠠⠎⠞⠁⠞⠥⠎ ⠠⠇⠊⠝⠑</h2>
<p>444</p>
```

## Interactive Form Fields

to do

## Line Numbered Text

See [issue 71](../../issues/71)
to do

## Links

to do

## Lists

Tags used: `dd`, `dl`, `dt`, `li`, `ol`, `ul`

See [issue 68](../../issues/68)

Various document elements can be coded as lists. This includes numbered and bulleted lists, glossaries, tables of contents, indexes, footnote definitions and poetry.

A lot of the precise formatting detail is left to CSS. This would include left/right margins, any need for blank lines above/below, any generated symbol (bullet, number etc) and so on.

### Example: simple list

In this list, all formatting detail is left to the CSS. Thus, this is a "default layout" unordered (bulleted) list:

```
<p>⠠⠎⠓⠕⠏⠏⠊⠝⠛ ⠇⠊⠎⠞⠒</p>
<ul>
  <li>⠠⠉⠁⠗⠗⠕⠞⠎</li>
  <li>⠠⠉⠓⠑⠑⠎⠑</li>
  ...
  <li>⠠⠞⠕⠍⠁⠞⠕⠑⠎</li>
</ul>
```




## New Print Page Numbers

Tags used: `span` (with specific attributes)

Note: the DPUB-ARIA module role of doc-pagenumber is used.

See [issue 70](../../issues/70)

A new print page number may occur either within or between paragraphs. Information in the CSS determines how the new print page number is shown in the braille output. The aria-label gives the braille that represents the actual number part of the page number.

### Example: Within a paragraph

The text of the paragraph is interrupted by the new print page number:

```
<p>⠲⠲⠲ ⠁⠝⠙ ⠁⠇⠇ ⠞⠓⠑
<span id="page23" role="doc-pagebreak" aria-label="⠼⠃⠉">
⠕⠞⠓⠑⠗⠎ ⠁⠛⠛⠗⠑⠑⠙⠲ ⠲⠲⠲</p>
```

### Example: outside a paragraph

The new page coincides with a heading:

```
<span class="keepwithnext" id="pagexvii" role="doc-pagebreak" aria-label="⠠⠠⠭⠧⠊⠊">
<h2>⠠⠋⠕⠗⠑⠺⠕⠗⠙</h2>
<p>⠠⠞⠓⠊⠎ ⠃⠕⠕⠅ ⠊⠎ ⠁⠊⠍⠑⠙ ⠁⠞ ⠲⠲⠲</p>
```

## Paragraphs

Tags used: `blockquote`, `code`, `p`, `pre`, `samp`

See [issue 67](../../issues/67)

Specific formatting requirements such as margins, blank lines, keep together and so on are controlled with CSS attributes.

### Example: Basic paragraph

Here is a simple "ordinary" paragraph. The words will be wrapped to fill the available space on the reading system:

```
<p>⠠⠞⠓⠑ ⠟⠥⠊⠉⠅ ⠃⠗⠕⠺⠝ ⠋⠕⠭ ⠚⠥⠍⠏⠎ ⠕⠧⠑⠗ ⠞⠓⠑ ⠇⠁⠵⠽ ⠙⠕⠛⠲</p>
```

No CSS information is given here, so the settings for indentation and blank lines will be the default settings in the style sheet.

### Example: Two types of paragraph

This example includes two different kinds of paragraph. The "class" attribute in the second paragraph points to additional details given in the CSS file to change the margins. The CSS is not shown and the class name is for illustration only

```
<p>⠠⠞⠓⠊⠎ ⠊⠎ ⠁⠝ ⠕⠗⠙⠊⠝⠁⠗⠽ ⠏⠁⠗⠁⠛⠗⠁⠏⠓⠲</p>
<p class="display-57">⠠⠞⠓⠊⠎ ⠊⠎ ⠊⠝⠙⠑⠝⠞⠑⠙ ⠲⠲⠲</p>
<p>⠠⠁⠝⠕⠞⠓⠑⠗ ⠕⠗⠙⠊⠝⠁⠗⠽ ⠏⠁⠗⠁⠛⠗⠁⠏⠓⠲</p>
```

### Example: Preformatted text

The following example uses the `pre` tag for text which must appear exactly as shown: spaces and line breaks will be preserved, text will not be wrapped to the available space.

The following example is a couple of bars of music in the bar-over-bar format. The "keeptgr" class (name for illustration only) in the CSS would make sure the lines are not separated over a page break.

```
<pre class="keeptgr">⠁ ⠨⠜⠨⠝⠫⠳   ⠺⠄⠽⠉⠵⠹⠧  ⠨⠎⠳⠰⠹
  ⠸⠜⠐⠙⠓⠋⠓⠶ ⠑⠓⠛⠓⠙⠓⠋⠓ ⠙⠐⠊⠛⠊⠐⠙⠓⠋⠓
</pre>
```

## Running Page Headers and Footers

to do
See [issue 66](../../issues/66)

## Tables

Tags used: `table`, `tbody`, `td`, `tfoot`, `th`, `thead`, `tr`

See [issue 69](../../issues/69)

The semantic description of the table (that is, what each cell contains and any associated headings) is given with the standard tags for tables.

Tables may be laid out in several ways in braille, the best method may depend on the available space on the reading system, or a user may choose to override the default. Details of the table format and relative sizes of items is defined in the style sheet.

### Example: Basic table

The following is a simple table showing names and scores (perhaps at a game):

```
<table>
  <tr>
    <td>⠠⠚⠕⠓⠝</td>
    <td>⠼⠃⠑</td>
  </tr>
  <tr>
    <td>⠠⠍⠁⠭</td>
    <td>#ag</td>
  </tr>
  <tr>
    <td>⠠⠞⠁⠗⠁</td>
    <td>⠼⠃⠓</td>
  </tr>
</table>
```

### Example: Table with defined headings

Add headings to the previous table:

```
<table>
  <tr>
    <th>⠠⠝⠁⠍⠑</th>
    <th>⠠⠎⠉⠕⠗⠑</th>
  </tr>
  <tr>
    <td>⠠⠚⠕⠓⠝</td>
    ... (as per previous example)
</table>
```

### Example: Using thead and tbody

Using a table header and body section, the table headings can remain fixed on a multiline display, or will be reiterated at the top of each embossed page.

```
<table>
  <thead>
    <tr>
      <th>⠠⠙⠁⠞⠑</th>
      <th>⠠⠙⠑⠎⠉⠗⠊⠏⠞⠊⠕⠝</th>
      <th>⠠⠉⠗⠑⠙⠊⠞</th>
      <th>⠠⠙⠑⠃⠊⠞</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>⠼⠛ ⠠⠚⠥⠝</td>
      <td>⠠⠉⠁⠎⠓ ⠺⠊⠞⠓⠙⠗⠁⠺⠁⠇</td>
      <td></td>
      <td>⠈⠎⠼⠁⠚⠚⠲⠚⠚</td>
    </tr>
    ... (further rows)
  </tbody>
</table>
```

## Text Breaks

to do

