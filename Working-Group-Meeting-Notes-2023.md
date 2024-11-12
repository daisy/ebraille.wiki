Notes from 2023 are kept here. Dividing notes by year will make them easier to edit. Previously the notes had gotten so long that editing was becoming an issue.

# November 14, 2023

## Attendance:

Avneesh Singh, Beth Pieters, Charles LaPierre, Christian Egli, Dan Gardner, Doug Schepers, Edwin Wong, Francisco Martínez, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jennifer Sutton, Jmegginson, John Ylioja, Ka Yat, Matt Garrish, Michael, Richard Orme, Robert S. Jaquiss, Sarah Welch, Susan Osterhaus, Svetlana Vasilyeva, Willow Freeman

## Notes:

### Metadata Question

https://github.com/daisy/ebraille/issues?q=is%3Aissue+is%3Aopen+label%3Ametadata+-label%3Aquestion

What are things we can close without implementing, things to add later, and things we need now?

#### Things to close without implementing

-contains alt text – we discussed making it a requirement for tactile graphics to have alt text. Then seems redundant to have metadata on alt text as well. This is closed.

-designate math code – braille code should cover all we need for this. 

James B – Is one of them meant to be primary braille code?

Willow F – you can list them in order in the metadata. Closed

#### Unique identifier attached to the file. 

Willow F – has been tried before. Hard to generate, hard to use. Might not be super useful. If file has one – include the ISBN.
 
James B – we have ISBN and internal identifier for things without ISBN

Willow F - does it get too muddy if we have identifier across organizations?

Doug S – make it optional, not unified. 

Christian E – optional sounds good

Matt G – agree that hard to get all on board, technical side is doable.

Doug S – could have field be an array of objects with the label of it. Each organization can have own identifier, don’t have to overwrite previous id. Place to store your organizations organizer.

Willow F – like it, and it allows you to somewhat track a file. 

#### The rights metadata

Willow F – to me it seems very words and potentially an issue you might not want to deal with

Robert J – Bookshare on files has a while section/page at beginning that it is a Bookshare book and not to share.

George K – requirement under copyright exemptions that you have to do this. Marked with beginning and end allows the library to put their own statement and copyright info

Willow F- lets open an issue on this

Richard O – good place to indicate when things are under a creative common

Matt G – a set of elements that are required, then other metadata may be optional, so people can access if they have a purpose for it

#### Grade level 

Willow F – to me seems confusing. 

Matt G – educational, value to it in education publishing, maybe not a core requirement, but can be helpful if accommodated.

#### Subject

Willow F – feels like same problems as grade level. Maybe decided at the local level

#### Extent of excerpt of incomplete transcription

Willow F – think will be instance of incomplete transcription common thing to only transcribe half a book. Before each file was in a folder to make a whole file. With ebraille, going to be in a zipped folder, that will not be as quick/easy for end user to check how much has been transcribed.

Charles L- on a Mac renaming an epub to zip doesn’t work. That only works on pc

Willow F – could it just be chapters?

James B – could have an entire book with no index – still partial. Or entire book with no diagram – still partial. 

Dan G – partial / complete. Then another field on what is present

Doug S – see the metadata as a filtering system for repositories

John Y – in a lot of cases, if not there, then we assume a complete thing?

Richard O – don’t want people to interpret the complete metadata when absolutely everything with metadata is.

Jennifer D – do we only want one – assume it is complete unless otherwise indicated

James B – do we have any accessibility data

George K – tons of accessibility metadata in epub. 

James B – so missing in our MVP completely

Willow F – For MVP, we can always reword it later.

#### Producer name

Avneesh S – having it optional, can revisit if make it non optional in future

# October 31,2023

## Attendance:

Alexa Miller, Alice O’Reilly, Avneesh Singh, Charles LaPierre, Christian Egli, Dan Gardner, Doug Schepers, Edwin Wong, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jennifer Sutton, Jmegginson, John Ylioja, Matt Garrish, Robert S. Jaquiss, Sara Larkin, Sarah Welch, Steve Noble, Willow Freeman

## Notes:

### BRF sample

James B – Can you mark it French inside Word document? The second table is 28 columns wide, should we transpose the table to be only a couple of columns wide?

Willow F – can make it simpler, but wanted a table that was too wide for braille paper. Also did not want to leave any countries off the table.
 
Willow F is sharing screen of BRF document

Willow F – with braille you can key a table. In BANA rules you can come with shorthand to make a table easier. Wanted the table to be awkward to transcribe. But not too burdensome. Wanted to see how different countries would translate it. 

Jennifer S – you don’t just make changes to what is presented in print, you have to explain changes in transcriber note. 

Doug S – if I had a table this long, in html would change some content to abbreviation table.  In html for the printed version would abbreviate things. Was wondering how that kind of abbreviation might happen in braille

Willow F – abbreviated as written.

James B – we sometimes do shortened column header, like a grammar table from a language textbook has abbreviated column headings to save space. 

Willow F – want to go back. If you do make changes to this table you would put a transcriber note. We listed that we wanted transcriber notes. If your code does not need a transcriber note for this document – in the note section write that you did not need a transcriber note

Doug S – does seem like should be a semantic way to indicate a transcriber note

Willow F – our concern with this document is less the markup, and more the CSS. 

James B – one example is the underlining of heading is different in different areas of the world. In the UK have end markers.

Robert J – if you were to key a table – would you then make a list in the transcriber note about the table being too long to braille?

Willow F – more or less that is what you do.

Willow F – will make the table shorter, but still too big for a braille page.

James B – if you make it so that the table would fit in tabular form if transposed, then might take away opportunity for transcriber note. 

Willow F – tried to get multiple things in document. 

Willow F – looking at math samples. The idea is something that would not fit on one line.
 
Doug S – none of this content is available in the html version. 

Willow F – good point. Had made the html version mostly for the table. Will revisit that.

Willow F – next is the simpler example – the numberline – it is just a picture of a numberline, did include alt-text. After that are 4 vertical equation problems. Also called column equations. Alt text included. Then an inline example. Then two examples of computer code. The whole document is 10 pages.

Christian E – for things not used in location, will they be in MVP?

Willow F – not necessarily. For things in document that your country does not do, or in a different way. That is good for us to learn now. 

Jen G – who will do the document from BANA?

James B – add index? 

Willow F – will find an index and copy and paste into the document

James B – sample piece of music? Six bars of music have been created. 

Christian E – this really blows up the scope of the document to add music.

Willow F – keeping music as a separate document. In the USA only between 5 to 10 certified people in the field. 

Robert J – sad that so few music transcribers

Jennifer D – the numbers do vary, but more than 10. 

Willow F – the number is probably just the ones working and not just at a school or similar organization.

Willow F – will review the document for accessibility again. Will also simplify the table. Try to get out by the end of the week

### Metadata

Willow F – by having tickets it should make it easier to discuss where there are issues. https://github.com/daisy/ebraille/issues?q=is%3Aissue+is%3Aopen+label%3Ametadata

James B – the metadata thing that needs to be added is 6 dots vs 8 dots

Willow f – don’t think we have a ticket yet

Doug S – will add right now

Doug S – question. The metadata especially if talking about a document with multiple original sources. You might find that each of those has their own, like a whole bunch of different features from different books. Not everything in one document is going to be consistent. There seems to be an assumption that for some values there is a single correct entry. Where multiple might be needed, like an anthology. Two ways to handle. 1. Master metadata. 2. Per section metadata that pertains only to that section. 

Willow F – I see what you mean. You can have a document with English and French. So, metadata for language would be English, French. With language used the most in the beginning. For braille code UEB, French. That is what I was imagining for one metadata for whole, and mot make too difficult

Jennifer S – we already have precedence – for what libraries are doing for anthologies in brf. Would it be easier to replicate what already exists? 

George K – we are talking about published materials as opposed to a document that someone is creating from various sources. Nothing the primary source. Indicate things that are relevant to braille

Doug S - the other thing I noticed, some seem to be duplicated with 3 or 4 different issues for unique identifiers. 

James B – copyrights and rights are almost the same as well

Doug S – go thought and see if we need or differentiate in a different way.
 
Willow F – we can close things as completed. 

Willow F – when to meet next? Want to meet generally twice a month. Not sure if it is realistic at this time of year. Next Nov. 14th? Then decide when to meet next. We will discuss metadata. Next meeting to discuss any that seem contentious. The other aspect is the spec writing. Meeting with folk at Daisy and other experts.
# 
# October 10, 2023

## Attendance:

Alexa Miller, Avneesh Singh, Charles LaPierre, David Holladay, Doug Schepers, Dr. Alexander Hars, Francisco Martínez, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jennifer Sutton, Jmegginson, John Ylioja, Kim Charlson, Liz Schaller, Michael Cantino, Michael Ryan Hunsaker, Nicole Gaines, Robert S. Jaquiss, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Willow Freeman

## Notes:

Link to ai transcript - https://otter.ai/u/5g5J507QeDWej4lcBGiXYss3Gec?utm_source=va_chat_link_1

### Metadata

ticket: https://github.com/daisy/ebraille/issues?q=is%3Aissue+is%3Aopen+label%3Ametadata

Jennifer Sutton – if we are concerned about more than the accessibility metadata then an option is to check with contacts within the librarian community.

George – believe that libraries use the onyx metadata. This does not have the accessibility metadata piece properly mapped.

At the next meeting talk about what is unresolved. 

Nicole – you need to be careful on what you require – might end up with generic and not useful information.

Matt’s helpful comment - https://github.com/daisy/ebraille/issues/111#issuecomment-1753214086

Robert – any metadata on books that have tactile diagrams in it? 

Nicole – a proposed yes/no to indicate if contains tactile graphic or not. 

Doug – also working with ViewPlus on a different metadata standard. And designating different printer and embosser types. This project might be complimentary to this standard. 

Willow – has received feedback from tactile graphic artists on this – for instance different ways to do the color black, and only certain embossers can do certain ones. Won’t solve this, but good to be aware of. 

Doug – our project is working on that level of detail. 

### Formatting

Formatting Link - https://github.com/daisy/ebraille/tree/main/experiments/international-brfs

Willow – found surprising rules of some places adding braille characters after the heading. Several differences in how folks indent lines. 

James – the sheer variety in bullet points was surprising, as well as list items. At the moment, is UK is the only one to have a marker at the end of major sections?

Jen Goulden – think the ONCE one does have one too, or at least something similar.

Svetlana – we do use a whole line after h1. Will be submitted. Usually put headers on the left side, not centered. 

David- in Finland a blank line between paragraphs and then everything in the margins. Basically, everything is left justified

Willow – the need to push headings to a new braille page. At least in the examples. Several are doing it.

James – almost like an h1a and an h1b

Willow - sounds like all stuff that can be done with CSS. Printed braille page numbers might be the most difficult. Simple brf to get us going. Helpful to have another more that is a more advanced transcription. Can add some more complex things in. for example a table of contents, additional heading levels, technical material, line numbered text, different types of tables, boxed material, anything else?

James - Index, footnote, transcriber note

Jen Goulden - sidebars

Robert - endnotes

Jennifer Dunnam - symbol for braille characters that are not represented. Like emojis. 

James - computer text different than math

Robert – in print books, computer text seems to be different. 

Willow - feel like bold italics, and underline are covered. Maybe we need yellow highlighting. 

James - quoted material?

Willow - meant by its covered is that everyone is going to have a way to distinguish, or they will not care and treat them the same. Would not change how we do markup. 

Jennifer Sutton - thought UEB had some type of font indicator font symbol

Willow – it has transcriber font forms, which can basically be anything

Jennifer Dunnam - one exception is strikethrough 

James - a short passage in a different language and a short passage of music. Code switching. 

Willow - don’t have tables, but need them, and lots of different kinds of tables. 

Doug – in html the code element indicates that something is a technical code. Nothing to distinguish what type of code it is. Useful to add things useful for AT, and not just braille in general

Jennifer Sutton - we are focused on braille, and that screen readers are out of scope. 

Avneesh – what is the purpose that we want to solve with this exercise? 

Willow - to my thinking, we don’t know what we don’t know. Can do music as separate file. Severe shortage of music transcribers. Want to establish what the minimum that braille needs in CSS

Susan – number lines that are completely done in braille. 

Willow – maybe different advances files for literary, math, music

James – different programming languages, don’t think it is good to have a vocabulary of programming languages. Distinction between math and computer programming might be a valuable one. 

Symbols for word pronunciation. Is that a multinational thing? How is it done in other braille systems? Things like menu items like on a restaurant menu. 

Jennifer Sutton – these files will be helpful in the future to help reading systems and authoring tools. 

Willow - a good test of ebraille when the file type is ready. Will have the example. James will make example of music braille file. 

Next meeting on the 31st of October.

# September 26, 2023

## Attendance:

Alexa Miller, Avneesh Singh, Christian Egli, Dan, David Holladay, FMC, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jennifer Sutton, Jmeggingson, John Ylioja, Liz Schaller, Matt Garrish, Michael Cantino, Michael Ryan Hunsaker, Nicole Gaines, Richard Orme, Sarah Welch, Will Freeman

## Notes:

Future meeting dates: Oct 10, Oct 24, NOV 14

Nicole – collected all the requirement from the tickets in GitHub. Framework for capturing meta data. Main goal for today – getting input on what is included in the sheet.

James – lots of different prefixes. Any ways to make more uniform? What format is the metadata, this was not noted in many columns?

Nicole – metadata format will depend on what approach we take to the metadata. Several different items included as possibilities. What do folks deem essential for a 1.0 release? 

Christian – looking at metadata associated with Louie tables. https://github.com/liblouis/liblouis/wiki/Table-discovery-based-on-table-metadata#standard-metadata-tags

In the metadata for lib louis – indicated 6 or 8 dot, literary or computer braille. What is point of braille grade for example?

Will – was based on tickets. Was more to help libraries and producers of braille. More information for the libraries to organize it. 

Christian – note 6 or 8 dot braille?

Michael - The more fastidious the better for what we include regarding braille metadata. Bookshare has some books in EBAE that are labeled as “braille” and I end up with frustrated students.

Will – do not specify in metadata of UEB literary and UEB math – they are same code

James – it is very important for user to know grade 1 or grade 2. Do we need any metadata for braille music codes?

Jen – from an information perspective – noting music braille can be helpful and noting stuff like bar over bar

Will - ultimately take what Nicole has done and make individual tickets for each row and things not represented. People comment on them. Them at the end of the time period, things that was settled are resolved and become part of the spec. Discuss the items that need discussion.

Richard - row 28 reading system requirements – to what extent is it considered good practice to include items that can be derived from other metadata that exists?

Nicole – what are reading systems expecting as far as what the metadata is providing.

Doug - Pros and cons. Pro of having metadata be more inclusive is that it puts the burden of categorizing things that have the most resources. Metadata can get out of data with the content itself. Document can be updated and they forget to update the metadata. Would advocate for more inclusive metadata.

Will – it might be helpful to think about metadata wizard that has criteria and automated tool that you can run. 

Doug – leads to include it in the metadata.

Will – for the first spec go on the side of more

Matt – agree with being explicit and having one way to find information

Nicole – what is the essential metadata that a reading system needs?

Will – we have multiple use cases with different data requirement.

James – if your document has links to external resources, and no internet connection, then cant display the information, to tell use cant display document fully.
 
Will – combine NLA core element and other, or make our own thing? 

Nicole – looking for advice of others.

George – assuming including metadata in the file set of the book. Just start with what is required

Nicole – where do those requirements live?

Richard - Ask about the core metadata specification for the ABC Global Books Service

Doug – notion of asking partners what they need is a good way to go. There is some overhead in processing names spaced stuff. Using the stuff from schema.org might not need to be included in spec, since it is in spec elsewhere. Might be better to reference schema.org for that stuff. 

Will – we can take from multiple sources. But consistency is good to have

Avneesh- starting point is to figure out what is the conceptual minimum metadata we require. 

Nicole – what we have now as our starting point is based is on what was requested. Needs more specificity in some areas. May be able to jettison some items. 

Will – volunteers to divide table up and make tickets, then people can comment on the tickets

# August 15, 2023

## Attendance:

Anja Lehmann, Avneesh Singh, Bert, Caryn Navy, Charles LaPierre, Christian Egil, Dan Gardner, David Holladay, Doug Schepers, George Kercher, James Bowden, Jennifer Dunnam, Jennifer Sutton, Jmegginson, John Ylioja, Ka, Matthew Horspool, Nicole Gaines, Richard Orme, Robert S. Jaquiss, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Tkáčik Michal, Will Freeman

## Notes:

### International braille formatting document

Want to collect as many different versions as possible of this one document transcribed by the rules of the local code. Can translate into local language or leave in original document. Will collect document in GitHub. This document is very simple. Could do a more complicated document later. 
Richard – document looks great. 

James – probably a good idea to not translate it into a different language. Can help to find certain strings in the document. 

Will – agrees but does not want to stop people translating it. Did not want to make the burden too great for those not in a UEB location.

Anja – personally will not translate. In German speaking countries they usually have several ways to do something – not fixed rules for braille documents. For example – different ways to do headings.

David – parallel project like to see. Collecting short tidbits of information about braille formats. Might be easier to compare differences. Where he works has braille manuals from around the world. Working to push to get these online

Doug – thinking about different kinds of content – ordinals like 2nd 3rd, wondering about numbers being put in content. Might want to include more punctuation. Like semicolons. 

Will – great point that we do not know what we do not know. For instance, in UEB punctuation does not matter for formatting, but maybe in some places it does. 

David – do not know any languages that are right to left braille. 

Doug – in Japanese or other languages – they will frequently mix alphabets. Like one document might have different alphabets or language types using within one language. 

David – prepared a Japanese translator for Duxbury – has indicator to show were switching between alphabets. 

Doug – thinking of edge cases we might want to consider at some point.
 
Will – good to include in the more difficult document

David – For example Thai will be complicated. Tends to not have spaces between words, making formatting challenging. The solution Duxbury uses is a software that captures zero width spaces so a word does not get split between lines. Invisible symbols to indicate formatting. Recommends people download a third-party software for this case. 

Will – cannot cover all possible uses cases. But good to cover what we can

Charles – document stops at heading level 4. Recommends having up to heading level 6 to match html. Some braille codes have more than 4 headings. 

James – in the UK they only have a limited way to indicate headings, but each has variants. Recommends staying with 4 headings level for simple document. Can do more heading levels in the difficult document. What page size do we want? 

Will – best to use whatever your standard page size is. Makes us aware of different page sizes. 

Caryn – going back to multilanguage documents. UEB does have symbols to mark language changes.

Richard – hearing people like the idea that people like keeping the document simple and plain. What about the coverage question? Could we do something to reach out to languages and regions not represented in current call? 

Will – great idea. Can reach out to Daisy members and world braille council. Can see what is represented in call and what braille regions they claim – then can reach out to get other regions covered. 

David - in a lot of places people just use the software they have. Only a small number of locations where people are very particular to define braille formatting. May find that people in some braille regions may have braille formatting that default to whatever software they have access to. 

Robert – when you send in the document be sure to include what sort of braille code and paper size used in the submitted document

James – What about world braille formatting from Perkins institute?

David – just a rough guide mostly using grade 1 and no formatting. But it does list who sets the braille standard in each braille region. 

Tkáčik – will transcribe file for Slovakia. They use Duxbury and try to fit their formatting to what Duxbury allows. Many things fit nicely, but some exceptions. 

James – UEB has nothing to do with formats. The rule book for North America is from BANA. 

Tkáčik – making rule book for Slovakia currently. 

Will – we will ultimately need some meta data like page size, and some notes. Can include a text file with that information

David – people can add an extra braille page at the end with the information. 

Will – likes that – then they will not get separated. 

Doug – include a short questionnaire at the end to make things more uniform

James – might not be able to read other braille codes. Better to have as a text file for the extra date. Also, all name file in a particular way

Will – good point. Can email finished documents back to the list. Then Will can add them to get hub. 

Tkáčik – did not see the document yet. Suggest it is in uncontracted English to make easier for those in non-English countries. 

Will – good point. Well make document again in uncontracted. 

James – folks using Duxbury to translate as well. Would It be helpful to have DXB files?

David – think a BRF is all that is needed

Charles – do need to worry about italic and underline? 

Will – will add to the more complicated document. 

James – emphasis does have an effect. For example, paragraphs that are all emphasized. 

Will- can start on the more complicated version next month

Svetlana – seconds wanting the document in uncontracted braille

Will – important to start spec writing. Done inside GitHub. Estimated to take 3 months or so. Planning to set up a training on using GitHub to help with the spec.

Doug – has written several specs. Recommends tool called bike shed. It is easier to author in. People that are spec minded might have a separate meeting to help decide best way to go forward. Good distinction between authors and editions. Authors do not need much tech knowledge. Editor have more of the tech knowledge to format things correctly and check integration. Having multiple authors will help take advantage of the expertise in the community. Volunteers for some of the editing. Smaller group of editors. Larger group of authors. 

Charles - happy to help with editing. 

Will – if you would like to be an editor reach out to Will Freeman or the mailing list. Same thing for authors. 

# July 18, 2023

## Attendance:

Anja Lehmann, Avneesh Singh, Bert, Charles LaPierre, David Holladay, Doug Schepers, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jennifer Sutton, jmeggingson, John Ylioja, Ka Yat, Matt Garrish, Nicole Gaines, Richard Orme, Robert S. Jaquiss, Sara Larkin, Sarah Bradley, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, William Freeman 

## Notes:

### Class Names

William F – Complicated because we can almost do whatever we want. Can use class names to differentiate between different types of paragraphs. 

James B. – Do we need to define the class names? The class names can he whatever they like, and if the html matches the CSS it works. 

William F – If we can agree on a set of class names, then not overwhelming amount of CSS files. Good to work with a common set of information. 

James B – The CSS will be packaged with the eBraille. The other advantage he sees is navigation and what we want to navigate to. We still must define what kind of items we want to jump to. A particular class name could mean that we jump to a particular type of thing. For instance, transcriber notes. Another reason is reapplying formatting rules. 

Jennifer S – Book sharing through library sharing book – standardization could really help. Thinking about existing authoring tools – do they already implement something like class names that we should build upon? 

William F – As far as he knows – no. 

Matt G – Having these standardized class names potentially allows user agent to define style sheet. Help to not repeating CSS over and over again for every book. 

Avneesh S – Can work in some situations. In regions like North American can have a BANA style sheet. So, the BANA CSS will override the CSS of other regions. 

Doug S – Likes the idea of customizing style sheet for particular environments.  We need to think about localization and context. 

William F – For the most part people are not doing to hand code an eBraille file. They will usually work inside a software such as software. When they go to save as an eBraille file – the system will automatically apply the class names. 

James B – About not including a CSS file – sees as extremely bad form. Left as the mercy to whatever the reading system will do. Bad form generally to not include CSS file with HTML. The BANA template has 159 styles. The UK has 84 styles. 

Matt G – Microformats – where tagging classes have been done before. 

George K – In Scandinavia – they have standardized class names they use with their contracts in India. They have written a script to validate the classes used in these converted documents. Generally hard to do – you can put any string in a class. Not a reserved word list. One of the problems we must address – the class names and how we deal with misspellings and different languages. The default style sheet is going to be important. You have a heading and each one has default presentation, and the paragraph has the default. If we use the default most of the time, then we do not have to make a cascading style sheet. When we are doing conversions from EPUB to EBRF – unless a human being can look at the appearance then we will have to use the default style sheet. Anything from automatic conversions are going to be using the default style sheet for everything. 

Charles L – The default style sheets will not have a class – it will be built in. You will not have to add in something unless you want to deviate. We need to add way it is presented when going between different countries. You also want to hide things at times such as transcriber notes. 

William F – Got a ticket started. For hiding we do already have a ticket. 

Avneesh S – Everything may not fall in classes, many things already standard in HTML. Once used all the standards, then can use classes. This reduces the number of classes. We should identify the most important things we need classes for. 

William F – Good direction. Will be helpful to work on this on GitHub

Doug S – A way to think about this is selectors or CSS patterns instead of classes. 

John Y – Can make a baseline. Combing semantics. More deeper roles for more braille specific things. 

William F – Let’s try to get a baseline of how we will tackle this. 

Nicole G – About 8 tickets in GitHub already for meta data. A need for different types of meta data. Taking a first pass on use cases and recommendations. Seems like in the trade market more of a focus on onyx instead of meta data in the document itself. 

Doug S – Way to work in a modular way for different industries to work on? Separate specifications for something like this. 

Avneesh S – Lets settle on a conceptual direction first. 

William F – Will make a ticket for the idea of starting with braille need for formatting, then decide can it be handles by tagging, if no move on to aria dpub, then move on to class names and can we agree on a class name. 

James B – The html tags give you the semantic info, the dpub aria adds to that. Every element needs formatting information – either a default or an exception such as a class. 

William F – still have some questions to settle. Can continue discussion on GitHub. 

# June 27, 2023 

## Attendance:  

Sarah Bradley, Caryn Navy, Robert S. Jaquiss, William Freeman, George Kerscher, James Bowden, Nicole Gaines, Avneesh Singh, Christian Egli (SBS), Jen Goulden, Bert, Doug Schepers, Ka Li, David Holloway, Michael Cantino, Sara Larkin, John Ylioja, Matt Garrish, Sventlana Vasilyeva, Jennifer Dunnam, Jennifer Sutton, J Megginson, Susan Osterhaus, Matt Garrish, Anja Lehmann, Basile Mignonneau  

## Notes:  

Meeting once a month in July and August – go back to two times a week in September. Next meeting July 18th. Then August 22nd. This is to accommodate summer travel schedules. 

### Ticket #74 Tags for Links 

William – In links you have anchor tags in html. href attribute tells it where to go.  

Example: a href="url" link text /a  

Example: a href="https://www.w3schools.com/" Visit W3Schools.com! /a 

Anything we need to do that is not standard?  

James – these specifications need to be addressed: Same page links, different file in the same package, jumping to another ebrf, Another ebrf outside the bundle, Another resource not an ebrf (website) 

William – In the eBraille bundle – have files within zipped folders. Combined files become very large and hard to open. Have separate volumes as separate files within the bundle. Link can also point to an external resource.  

James – Links to files within the package have to be relevant links. 

William – Lets think about it. 

Doug – Links are often used for footnotes. Special footnote property in epub? The navigation back to the original place also need to be considered. Target attribute – the target is intended to change the context. Might open in a new tab for example. Can see links open model dialogues. Need to think about target attribute and whether it needs a special value 

James – Backlinks is covered by ticket 16.  

William – The reading system would have to handle backlinks. Will need to talk about target attribute.  

Matt – Linking between publications can be very problematic. Epub still has many issues with this. 

Robert – Think we would have to make sure that a reading system must have a way to back up to the previous page.  

George – We want to be able to select between grade 1 and grade 2 braille. Links to other locations withing the publication would be to other files with the same grade of braille. Another reason linking between publications can be problematic.  

Avneesh – Focus on main points of links first. 

David – Use of anchor is very problematic. Think about the implecation. Are we making something that only works in non-paper environments?   

William – Links are a thing that are only going to benefit dynamic braille. The main purpose is for navigation. The inclusion of links is a benefit of the new file types. Paper braille will still be able to emboss the text.  

James – You have a file, or a hash sign, or a file a hash and an id.  

Doug – For print braille – do we want to have an attribute that offers a print attribute to the link. Kinda like alt text? Would that enhance a static braille experience? We might provide a way for author to provide explanatory text about the link.  

William – Good point Doug. Make a ticket about it to go over after the mvp. 

Jennifer – Thinks it is an interesting idea. Feels a bit out of scope for the first version. Thinks that this deals with links where you create a paper version and a navigatable version. Hunch is this is something that an authoring tool would do 

Doug – Good point. Will raise an issue. 

George – Think that for internal links we want to make sure that not full file name is used - just the id. A convention that we would adopt in coding. Reading system must take you directly to the id. Many times, we see that the reading system just takes you to the file currently in epub and not the exact spot. 

William – Use the anchor tags, use the id for internal, href for external website.  

James – The id is the destination? Then we would use href. 

William – Going to close this. Wiki will have examples. Thanks James for working on that. Link: https://github.com/daisy/ebraille/wiki/eBraille-Examples  

### Tags for footnotes and endnotes  

James – The semantic information needed. No standard html tag for a footnote. A footnote is not the same as an ordinary link.  

Avneesh – Part of the aria specification.  

Matt – Essentially it is a set of common publishing semantics. These came out the epub conventions.  

George – Specification 1.1 in epub aria. https://www.w3.org/TR/dpub-aria-1.1/  

James – Note ref is the footnote reference and dot footnote is the correct placement. 

George – This gets applied to the anchor tag.  

William – So this is standard and accepted. Any reason we should not use it? 

Robert – We ought to use the current standard.  

John – In notes specifically where end notes specify a container of notes. Each one would have an identifier for individual 

Matt – One of the changes required of us by aria group in 1.1 versus 1.0. It basically breaks the list model that they have. We should be following the 1.1. 

Avneesh - The main purpose is to provide nesting.  

William – Added notes to ticket.  

James – In a print book, footnotes appear at the bottom of each page. Not always true of a braille book. Any real bearing on eBraille?  

William – Good question. 

Doug – That is a styling issue in my opinion. The important thing is the relationship between the link and the content.  

James – Less relevant to dynamic braille. More relevant to hard copy. 

Doug – The semantic structure of the markup does not take it into account. The renderer will have its own rules for how it prefers to do those things. 

James – Believe that it is a transcriber decision normally 

Jen – It can be. The transcriber can make the decision to move them.  

William – Think we are getting into how the writing system will work. The link and the role will only be used in a dynamic way. On the reading system to render that. 

George – Footnotes are part of the content. They are not hidden somewhere. Readers will encounter even if they do not engage the link 

William – Made a note of this to review after mvp. Will look at the graphics in July.  

Robert – I think we can close it. 

William – Closed, but people can still comment on closed tickets. Tags for graphics will be the next thing looked at in tactile graphics task force meeting. Then our next meeting will be over tags for graphics.  

James – Not sure how to do page numbers in running headers and footers for braille versus print page numbers. 

William – Will need to address metadata next. CSS task force has been established and is getting started.  

# June 13, 2023

## Attendance:

George Kerscher, Sarah Welch, Richard Orme, James Bowden, Caryn Navy, William Freeman, Christian Egli, Peter Brass, FMC, Svetlana Vasilyeva, Bert, Reiner Delgado, Matthew Horspool, Anja Lehmann, David Holladay, Avneesh Singh, Dan Gardner, Jen Goulden, Jennifer Dunnam, Jennifer Sutton, Jmeddinson, John Ylioja, Matt Garrish, Matthew Horspool, Robert S. Jaquiss, Susan Osterhaus
 
## Notes:

### The Tactile Graphics Task Force would like to recommend the following: 
Use IMG tag for SVG, PNG, and JPG. Also support embedding SVG directly into html using the SVG tag. Required attributes: width, height, alt text, and src. Optional: Would like to include extended description, potentially include media, and an audio recording tour of the graphic. For extended descriptions, we recommend that they be used with complex tactile graphics. 

Recommend using aria-details and the details element for extended descriptions. Could also potentially include an audio file that covers the "tour" aspect using the details element. 

For media, we recommend specifying the preferred output type of the graphic (multi-height, paper, dynamic, etc.) when relevant. Not sure if media will work the way we want it to here since media seems to be deprecated in CSS. 

### Anchor tag

Use "a" tag with download attribute for PDF. 

Would like to include as much of the same information here as is possible but may be limited by the anchor tag itself. 

The implementation detail here is that the user will be reading the main file and then come to the download link for the PDF, they will activate that link and then the PDF will be opened. Once the PDF is opened the user will review it and potentially want to navigate back and forth between the PDF and the text. Importantly, when the user closes the PDF, they will want to remain at the same location in the text they were at before closing the PDF.
 
James - What happens if the system cannot handle it?
  
William - Up to the reading system 
 
James - What about a very simple system, such as BRG. BGR equivalent to BRF but for graphics, very simple.  What about labels for diagrams? How will that be handled?  

William - SVG it is easier, there are built in ways, to assign where it goes. As well as PDF, you can have text as an image and text as a graphic, which might cause issues. We can make recommendations. 
 
James - Did it make it in a ticket? 
 
William - Will add 

Avneesh - It should have its own ticket  

Robert - I would think you could label in a PNG file drawn in 
 
William - We can make recommendations  

Richard - BRG or braille graphic files, are full page graphics. 
 
James - Not correct, can be any size you like.  

Caryn - Does not have to be full page (from Duxbury) 
 
William - We can go back and address after we investigate more. 
 
Christian - To me BRG seems more like a faster format as opposed to a more flexible vector format like SVG 

William will put in a ticket regarding graphic labels 

James - Issue if the labels are a part of the graphic, it will get lost or distorted during zoom in/out 
James - Alt text mandatory?  

William - Mandatory and description are also recommended.  

Richard - What are the units of height and width?  

William - Characters are not defined. Braille cells or pixels?  Could be its own ticket. Unit formatting requirements are its own ticket. Open question in a different ticket.  

James – Is it possible to have graphics besides for pdf to be a link – user presses a button to open the file?

William – That would be on the reading system. Concern anchor tag could not contain as much info as an image tag. What would be the benefit of anchor tag?

George – Problem with PDF – completely different parser. Outside of the XML processing tools. Outside the normal flow of content. 

William – Cannot use image tags with PDF – technically can use the anchor tag with other file types – do we allow?

James – Have an anchor to another page in your file – has SVG as an IMG. The advantage is that it is more interactive.

Avneesh – Specifications say this is the way to do it. Do not specify to not do something. User can go outside use case if they need. 

Richard – Recommendation from the working group looks good

George – Think we need to flag this behavior of the pdf in some way. Downloading versus opening

John – Authoring tool? Leave up to the author? 

William – Will need to define what information can be included with the anchor tag. Might be best as a discussion via the ticket

George – No problem adding a details element following the anchor. Can write a rule in the validator that analyzes if anchor goes to a PDF then detail element is needed. 

### Boxed material

William – Boxed material is the next topic. Boxes are handles in different ways. Suggestion is to use a div. it is a element that takes up the entire line. Does lose some functionality. Using CSS to populate the number of braille characters necessary

Robert – One div, more div would add complexity. 

James – In favor of a single div

George – How do we know that this is a special div that has meaning?

William – Class to specify – like box

George – Not really reserved words, but a convention that is used. Attribute could be added with specific words that can be validated. An approach to adding semantics to this. 

William – Separate discussing with the use of classes versus attributes. 

# May 23, 2023

## Attendance: 
FMC, Sarah Welch, Avneesh Singh, Jennifer Sutton, William Freeman, Robert S. Jaquiss, George Kerscher, Tkáčik Michal, Svetlana Vasilyeva, Richard Orme, Susan Osterhaus, John Ylioja, Anja Lehmann, jmegginson, Sarah Bradley, James Bowden, Charles LaPierre, Paul, Steve Noble, Danielle Montour, bert, Dan Gardner, Reiner Delgado, David Holladay 

## Notes:

### Line numbers in text.

Jennifer – Need beginning and ending notations to tell system to leave it alone. 

James – The reading system knows that when it ends it can use the whole line length again. 

Jennifer – Poems for instance need their lines to not reflow. Same with legal documentation. 

James – Think that is a slightly different issue. Line number in UK appears on the line in braille on the line where that line occurs in print. Whether as ordinary paragraph or all lines starting at the left are a decision you have to make.

William – Thinking of prose. Transcriber would put the line number where it begins. Reading system would know how to interpret it to displace the number where needed. 

Jennifer – Reading system can know about reflowing and wrapping around

James – Markup can also include where you want a new line whether it is numbered or not

Robert – Will the number of the line be included in the code, or will it be system generated.

James – It will be written in. Page numbers also must be specified. 

James – Remember that the separate issue whether the number refers to placement in braille or print. That decision is down to the author. 
Robert – Thinks the number will often refer to printed text.

James – Frequently it is this way, but not always.

William – Using role can identify if print or braille line number. Any objections to resolving this with the plan to format with id, role, and aria label? Use CSS for reading system to know where to place it. All line numbered text can be contained in a div identified with a class or attribute that denotes that it deals with line numbers. 

No objections noted. 

William – Goal by next month to have basic document showing how ebraille can work based on what has already been decided. 

James – Willing to help if shown how to make a wiki. 

William will reach out and help James get started

### Issue 72 

William - Different ways to do emphasis. Thinks better to be specific. Span can be over relied on. Em for italics, u for underline

Jennifer – Screen readers are late to the table in supporting mark. Something to be aware of,

William – Mark up is not being used to create braille characters. 

James – Wondering how we might cope with issue of braille characters already included but hiding them retroactively. Could use span around those indicators. 

William – Seems like it will bloat the size of the flies considerably. 

James – Need to discuss how important it is to hide / show indication of bold.

Richard – What’s the role of bold in braille? Is it more typographical?

Charles – A lot of controversy over bold vs strong. Do screen readers change behavior based on this? Publishers are doing this incorrectly. Trying to educate publishers to use emphasis, bold, and italic correctly.

William – Use em or strong when emphasis is needed, and bold when something is just typographical.

James – Practical use – all tags are the same, makes no difference in set up. 

John – Still have issue when more information than necessary is presented and braille has to choose to hide some of that.

Jennifer – Separating specific attribute in braille – think we should stay away from that. Bold be bold. Italics be italics. 

William – Agreed bold with bold. User with dynamic display can pick and choose which emphasis to view. Do not know how to enforce in creation of the files.

Robert – What happens in a print book?
 
Richard – Where there might be something typographical done that is not really emphasis. Allows for future use cases. 

Avneesh - This is version 1.0 – lets keep things simple.
 
William – Are we fine with making this option available for em for strong, b for typographical, underline u. Mark up with clasp, to cover things not covered by standard html. 

James – A lot of this will be dependent on transcriber. Bana folks – what do you have?
 
William – Nicole could not make it. William will review and up update on ticket.

Bert – Do not quite get why tags like b and I and u exist. If something is bold but not for emphasis, then why would you mark it up. Would rather use a span and add a class so you can style it how you want. 

George – Many elements like a reference to a glossary term in print would be shown as bold.
 
John – Glossary item comes down to a semantic question. Why does it have the visual formatting that it has?
 
William – Span with class for all other types of emphasis.
 
Avneesh – Thinks that is a good direction.

William – Any tags represented and does not have ticket – feel free to make ticket. Seeing links and boxed material as remaining tickets. Graphics will be handled by tactile graphics task force meetings. 

### Ticket 73

William – Box in print around material, box is replicated in braille. How is this handled outside Bana regions? Suggestion in ticket is to handle as div. Handle entire box as div? Or do you treat the bottom and top line as separate div? Something better to use?
George – Think having as a container for box material. Boxes are normally one type of emphasis. Should fit into the flow of the text. One div for the whole thing

James  - Is CSS capable of one line at the top and on at the bottom?

William – Boxes allows for braille formatting rules

William – An issue is that you do not know length of line. 

James – CSS can do that part.

George – Does not consider the lines being part of the content. Finding a semantic way of expressing the content that is boxes. Sometimes it is a block quote. 

James – Emphasis is text decoration. 

William – You can have multiple things in a box. Many different types of boxes in Bana. A div with a class could handle that. Could even have an aria label if it has text in print. 

James – Is it possible to identify something in CSS to draw the lines of the box? 

# May 9, 2023

## Attendance:

Jennifer Sutton, Sarah Welch, Michael Hunsaker, David Holladay, William Freeman, Ka Li, Bert, James Bowden, Sarah Bradley, Svetlana Vasilyeva, Caryn Navy, Sara Larkin, Steve Noble (Pearson), Susan Osterhaus, John Ylioja, Matt Garrish, Anja Lehmann, Charles LaPierre (Benetech), Doug Schepers, Matthew Horspool, Beth Pieters 

## Notes:

Goals for the meeting are to discuss tags for tables, tags for page numbers, and tags for number lines.

William – With the tags for tables the html already has table tags built in. For instance, tr – rod, td – cell, th – designates cell to be a heading. Html also allows additional formatting such as emphasis. Does anyone think that the html handles tables is not sufficient?

James – Looking at ticket number 8, need to direct reading systems to read tables. This needs to be tag or attribute to tell the reading system the default way to read the table in braille. 

William – Might look into classes and attributes., after agreeing on basic tags.

James – The way to specify how a table is laid out in html: column is 50%width … – things add up to 100%. 

Bert – Do we have enough in html to represent tables – yes.

Charles – Agrees that we have enough. We should also use t head and t body so that we can designate column headers initially. Row headers in body. 
Charles – Not sure if t foot exists. Screen readers are doing well now in reading tables – only complex tables can be unclear – like with subheadings. 

James – Good thing about t head, it can get repeated on each page when embossed. 

David – For tables where you combine cells or spans columns – html seems overly complex for these types of tables to make sure processing goes smoothly. Example – one row where for a column you need to break it up into 5 cells in what would normally be a space of 1 cell. Example – what language is spoken frequently here? 

David is going to send an example to William

Bert – Even with complex tables – html should be able to handle it. Screen reader should know to which cells which header applies and should even be able to infer reading order. The coding might look nasty, not sure if we can come up with a different syntax that would be better. One thing in the past came across – sometimes when laying out a table with a list with multiple levels, and you repeat a header at some point with a shorter header for repeats. Might want to abbreviate stuff. Doesn’t believe way to currently do this is in html. 

James – How to abbreviate table headings. Looking at tickets 8 and 23. 

Doug – Has experience in w3c. He personally dislikes table syntax and would hesitate to lack parity with html. Value exists in modeling everything in html.

William – Use what exists if you can.

Doug – For abbreviated table headers in CSS the best way is to have a sticky header on t head. If repeating headers are needed, then have something that refers header back up to the original. 

Greg agrees with keeping in harmony with html. May want to add a different braille label then the traditional heading. Aria’s new version adds an Aria braille label. This was introduced for types of math labeling such as UEB versus Nemeth. 

John – for the table headers is an abbreviated attribute that is meant for screen readers for abbreviated headers. This is in specifications.
  
William – Thinks we will need a ticket on how to abbreviate headings.

No objections were noted from the group on using html tags for tables. 

 William – Html does not have a way to handle page numbers. In the USA and Canada, when the print page number first appears in the middle of a braille page it takes up the entire line. Will need clarification on other countries.  When the print number appears in the top corner it has to share space and be accommodated by the text. The proposal in the ticket is to handle page numbers in div tags. Div tags are a block element and does not have to share space with text when the numbers appear in the middle of the page. Span tags are midline elements and can share space with other elements. Ways do exist to make a div behave like a span and to have a span behave like a div. 

James – Thinks the discussion should be split into three parts: new print page indicator line, running print page number, and braille page number.

William – The braille page numbers will vary by reading system based on number of available cells. Print page numbers may be more useful if you want to know when you encounter a new print page. 

Bert – The reading system only needs to know style sheet and original print page locations.  

Jennifer – The print page number seems to be the most important. Different requirements may be needed based on embossing or reading on an electronic braille display.

William – The preference will vary based on user.

Jennifer – Daisy has spent a lot of time on this. Can we take anything from what they have learned?

Charles – Works in the publishing space. Example for how this is currently done:
<span id="page23" role="doc-pagebreak" aria-label=" Page 23. ">

James – The new print page number is the most important thing. Prefers using span over div.

William – Likes how this will address common problems and encompasses different numbering systems used for print page numbers. 

James – Where would braille be put in that?

Charles – put the braille in the Aria label.
 
William – Knows we have a lot of work to do on the CSS side. The exact braille you need to display would go in the Aria label.

David – Wouldn’t the exact braille needed vary between locations and languages?

William – This would put the onus on the reading system to figure it out. This is going to be true in other locations too. The issue with exact braille is that you end up encoding hard braille.  Number lines are also going to be complicated. Could not find a standard way to do line numbers in html. Proposes to use span tags and then could apply attribute or class. Then this could be placed inside other tags as needed. 

Jennifer – Thinks that numbers lines have been discussed with epub and Daisy. What are the use cases for line numbers?

William – The use cases with braille are textbook texts, novels, and poetry.
 
Charles – Authors frequently hardcode the numbers.

James - Line numbers can be like page numbers in how we handle it. In a line numbered passage of text you probably need to mark the beginning and end of it since margins might change.

William – Great point.

Charles – Thinks group into a section or other encapsulating framework in html.


# April 25, 2023

Agenda: Tagging

William reminded all to introduce themselves when they speak.

## Tags

There was some discussion last week. James put in some tickets related to tagging. We still need tags for different types of braille page numbers. 
William was thinking we could run through topics and address them, but he is open to suggestions.

## Headings 

Braille has headings regardless of region. HTML has tags for headings 1 through 6. These are commonly found on the web.

Running heads - These would appear on every braille page. If you are embossing the file, you want this to be embossed at top of page (or wherever expected), but they may be omitted on refreshable devices to preserve space. We should allow the user to call up the running head if they needed it. Should we tag these as H1? There was some discussion of using section headings and a running footer. William asked if anyone had thoughts about running heads.

James reviewed the entire list of HTML-5 controls. There are controls for header and footer, and these may be the best fit. William agreed that he would prefer not to use H1 for running heads while subordinating other headings. James cautioned that we should be careful about using heading tags for anything outside the heading hierarchy. Michael Hunsaker said we do not need to limit ourselves to what is built into HTML-5; we could use CSS to define running heads. James responded that so far, we have tried to use standard HTML tags where possible. Now we must decide if we want to design a new lexicon of tags. Hard copy is when these headers and footers would primarily be used. Different braille line lengths on braille displays may require different braille headers. 

William said running heads are one of the places where we can abbreviate. Titles may not fit on a 40-cell line. William is adding this as a comment on github. There is the potential to have different running heads for different line lengths rather than leaving this to the reading device. James would recommend using a header tag for the running head and then using classes in CSS to specify what braille to display based on line length.

William explained with mark-up, we are separating the presentation from the content. The HTML would be tags H1-H6, but then we can apply whatever attributes or classes we want. A class could tell the reading device to include (or not include) a blank line above and below the text. 

George said we should adopt the principle that the heading hierarchy should follow the hierarchy in the text (e.g., part - \<H1>, chapter - \<H2>, section - \<H3>). This is something Microsoft Word will check for. This also makes for easier and quicker navigation when you collapse different parts of a document. The style would be defined with CSS properties. You could have a heading level 1 for both a chapter title and the bibliography but with a different style associated with each. 

William said transcribers will already be trying to follow heading hierarchy as it exists in the book. It is a larger discussion whether we want to make a formal recommendation – this is venturing into defining the rules of braille.

George asked if the validator we create would flag it as an error to jump from \<h1> to \<h3>. James replied that the validator cannot flag that because if your document is badly type-set, we are not supposed to fix it. If original print is wrong, braille transcriber is not supposed to fix these. 

William suggested having a larger discussion about that at a different time.

James gave an example of a book with a heading 1 for chapters then skipped down to heading 4 for defined terms. Then it went back up to heading 2 for “section 1.1.” This breaks formatting rules, but it is not our place to change it.

Jennifer said braille is different from creating a digital book from scratch. Circling back to headings and headers, Jennifer suggested we are mixing topics. Headings for hierarchy are a different topic from running heads and footers. Michael pointed out that there are differences between embossing and braille displays. 

David Holladay separated the following concepts: in one book, you may have headings for chapters while other books may use headings for units/parts/etc. Different books will have different heading hierarchies. The same distinctions may be represented a number of ways. Electronically, on the other hand, we keep track of these as H1-H6. A third thing to remember is that traditionally in paper braille transcription, the only major decision transcribers make is whether to use major headings or minor headings. They decide what braille concept to apply to different levels. Whatever structure we decide on, we need to be fluid on all these different ways of looking at the hierarchy.

James said we can define what headings look like in a particular book. Per Mike’s comment, we only want to define headers whenever they change. Question – HTML has six levels of headings, but Microsoft Word has nine. Are we comfortable having just six or will we need 7, 8, and 9?
William thinks six should be enough. Classes and attributes can be used to create extra headings as necessary. George suggested flattening anything after heading six. These can look different based on CSS, but we don’t want to increase complexity of our spec for something rarely used.
Ron added in the context of a textbook with a complex structure, below heading 6, we want to be sure whatever we use is not only a visual change but will be able to be easily searched for.

James responded we would still be able to do this even if they are marked as H6. We should have a separate discussion about a list of things we want to be able to navigate to. This will be in part on the reading system, but we will need to identify what end users will want to navigate to.

Charles said while it is helpful to have the running head embossed in print, it is not necessarily helpful to have on a braille display. Will there be two separate experiences from the same eBraille file? William says yes! The running head has its basis in printing/embossing, but it is less necessary for braille displays. Sometimes it could be ignored. William suggested the running head and page number could be displayed by a “where am I?” command. Charles asked if this was reflected in a github issue. William will review the issues and add as a comment on ticket about hiding and showing. We have discussed the necessity to hide elements. 

James said that from a braille display point of view, he would not want to see running heads except as a response to the “where am I?” command. He shared the example of a chapter in a book where the chapter name is displayed at the top of each page. He will notice the heading of a new chapter before he gets to the running head, so there is no need to display it on every page. He suggested we never show the running head on a braille displays but to always show it when embossed. 

James brought up the “nasty cases” of things like indexes and lists of terms where running heads and footers show the first and last entry on the page. There was some discussion of this on github when it comes to footers. This might be outside this topic for headings, but we will want to address.
Avneesh encouraged the conversation to move forward. We can continue the conversation on the issue trackers in github.

Robert said in an embossed book, running headings are only on odd numbered pages for interpoint braille. James added this can be done in CSS.
Caryn said she has seen heading 1 used for the title, but she assumes we would use a <title> tag in HTML for the title of a book. William replied he thought the title would be included in metadata. James asked how we would tag the title page. William said these would be tagged as a list or as centered. It does not necessarily need a tag since it is all metadata anyway.

The group reached a consensus – we will use the header for running heads, headings h1-h6 for various headings, and then apply classes to differentiate among the limited set of headers. Footers are sufficiently different that they will need to be discussed separately from headers. CSS could be used to distinguish headers and footers, for example running heads in the footer. Avneesh asked that footers be a different conversation.

First closed issue! 

## Paragraph

The paragraph tag can be applied to any block of text that is “sort of generic.” It can be used for blocked, indented, or displayed paragraphs. \<p> is a good baseline for paragraphs. Are there places where the paragraph tag would not be appropriate? 

James said the question becomes navigation! We probably want a “navigate to paragraph” (any kind of paragraph). Do we need to be more specific? To navigate to a blocked paragraph, an indented paragraph, etc. etc. This would put requirements on CSS vocabulary. William said we will have to define these things in the class in order for CSS to properly display them. Braille regions have their own sorts of paragraphs which also need to be defined using classes. If reading system wants to allow that sort of granular navigation by paragraph type, this would be available as a CSS class. Are we fine using <p> tag for generic blocks of text, AKA paragraphs? Michael suggested we use the p tag for anything we would call body. 

James asked US transcribers if the many styles they use for lists were considered paragraphs in the metadata. William clarified these are generic styles. Jen said if she is transcribing something and uses a list style, it will automatically insert blank lines above and below the text. If she did not want the blank lines, she would the generic formatting. William lumped generic styles in with lists. The interesting thing is that just because we are using them with lists, that doesn’t mean we have to apply to rules of lists. Generic styles can have no rules except margins. James pointed out if you’re going to use a generic style, you need to define the semantic meaning of the block of text (ex: list class = 3 5). We need to settle this point before we release the spec, but we can move forward on the decision whether or not to use the p tag for generic blocks of text.

David said he was confused by this. To him, when he looks at braille formatting, there are all sorts of unusual situations. The most common things are the first level of heading, body paragraphs, and lists. These are most commonly used elements making up braille. HTML has the LI tag. The reading system needs to know that lists typically leave a blank line before and after the list. We can make anything a class. Why does this mean we have to render everything as a <p>? William clarified that not everything will be tagged as a paragraph. William says he sees braille as headings, paragraphs, lists, page numbers, and tables. If you have those things, you have covered the majority of it.

James added that there are other paragraph tags beyond <p>, like pre. While a block of text tagged with p will automatically word rap, a block tagged as pre will not. We need both. William agrees we need the pre tag, but we will use p for general blocks of text. Pre may need be used for matrices and music. George pointed out that the reading systems will have an easier time using the mark up for navigation rather than the CSS.

Closed the second ticket! We will plan to use <p> for generic blocks of text, and we will figure out classes separately.

James asked if we need a separate ticket for div and span. These are mentioned throughout the tag issues. We will need to use div and span, but we don’t need separate tickets for these.

## Lists

At least in the BANA region, many things are variations on lists. For example, an exercise (when you’re taking a test with a question at the top and answer choices beneath) is just a nested list with extra rules. For all the list-like things, we could use the normal list tags found in HTML and then differentiate them in the CSS. HTML has tags for ordered lists, unordered lists, and definition lists – is there a benefit to this kind of granularity? Or should we rely on CSS for the differentiation we may need?

George said in DAISY, they made the mistake of relying on generic list element. Having the three types of list is hugely helpful. We will also be transcribing existing content that has used these tags.

William replied that all braille will be represented by braille characters (including bullets). We are not going to leave it up to the reading system to decide where the bullets go. This will all be defined by the transcription process, whether by hand or by software. Conversion process would have to take a style that suggests a list is bulleted and then add those bullets to the braille version. This was his idea to simplify things and to not require too much of the reading system. 

James pointed out that the reading system will have to determine things like page numbers which cannot be determined at the point of transcription. The reading system must have the ability to produce braille numbers, and therefore it could technically do this for ordered lists. Numbers for ordered lists can be either in the margin or as part of the main block of text. He does not know how many braille transcription rules have numbers in the margin (numbered lists). The margin might have to change when you get to 10, for example. It is a little more complex than just giving the reading system all the text. You could say “ordered list” and then specify the text is in the document. You could say “Number style = none,” and then the text would be in the book. We will have to have numbering code in the HTML because of page numbers. 

William replied that the transcription software doesn’t necessarily know what the transcriber has done. The transcriber could be using the correct style (list, exercise, etc.), but they have gone ahead and numbered it themselves in the braille. In this case, James suggested we specify “Numbering = none” in CSS. William asked how transcription software would know. James explained this could be defined in the styles in CSS. William is not confused about the CSS but about the user experience. James clarified that if the numbering is in the text, then the reading system needs to be told not to add numbering. If the transcriber numbers the lists in the text, they could mark the numbering as none through the entire document.

William replied the way he would address it would be that the transcription software should add bullets or numbers you can see in your braille so that you know you’re not adding them (or that you’ve duplicated them). He thinks the complicated use of CSS could open documents up to user error.

Avneesh said reading systems can support a simplified list, but they may become more sophisticated over time. Why should we restrict ourselves? In our best practices, we can recommend the standard way. The other two types of lists can be noted as optional.
 
Our recommendation would be to use LI and UL, OL, and DL for lists and variations on lists. As a separate issue, we can recommend simple lists for now but leave the other types open for future use. 

List ticket is closed!

William thanked everyone for being here. Some of these tags are much more complicated than the three tags we covered today. If you have thoughts, please make comments online on github or through the mailing list. 

The next meeting will be on May 9th.

# April 11, 2023

## Housekeeping
The meeting was short this week because of technical difficulties.

James Bowden asked for “spaces” to be added to the agenda. William added this and said HTML tags will take up the majority of the meeting.

William will send a follow up message to mailing list and circulate the notes. He will also post last meeting’s notes this week.

William reminded all to introduce themselves when they speak.

William brought up the topic of meeting frequency. As we are getting further into creating the specification now, we may want to meet more frequently.
 
It was brought up in a DAISY admin meeting that many people will be gone in July and August, so work will slow for that period (vacation, conferences) and then again in November and December. Our goal is to release the first spec by the end of 2023. To meet this goal, it may be useful to meet more often in April, May, June, September, and October. William asked, “what do you all think about meeting twice in April/May/June?” He clarified it is ok if you cannot make every meeting.

Jen Goulden said this would be a good idea. The meetings are going to help drive the work forward.

James agreed and is happy to meet twice a month, especially when we’ve “got the real meat to sort out.”

George echoed this and said it important to meet every other week at this stage. He added that when we start again after August, we will be able to gauge if every other week was enough or if we may need to meet every week in the autumn to meet our deadline. At that point, we will be better able to assess how quickly we can move.

James asked if it would be worth having meetings specifically for those interested in a particular topic, like braille page numbers. Not everyone will be interested in this, but there is a lot of detail that needs sorted out.

William agreed this would be a good idea. He suggested we hold regular meetings in addition to supplemental topical meetings, which will be scheduled through the mailing list. Anyone can propose we need an extra meeting. We will try to do get as much done as possible in the main meetings, then we’ll meet separately for specific issues. William shared that the Tactile Graphic task force has a regular meeting the first Tuesday of each month. We will meet every other week, but we will need to skip certain weeks for TG task force meetings. Our next meeting will be April 25, then May 9, then May 23. After that, we will skip a week for the June 6 TG task force meeting. William will schedule these through APH. That way, there will always be someone available to handle technical difficulties.

## Spaces

James said he was not sure if we have agreed what character we want to use for an ordinary space in ordinary text. We had been talking about Unicode characters for braille. James came across a potential problem – according to Unicode’s website, a braille space is NOT a word breaking character. There was discussion on this in Unicode’s archive many years ago. Spaces may be a problem for us. The advantage of using an ordinary space is that it is “word breaking,” but it is not the correct width; braille spaces, on the other hand, are the correct width but are not word breaking. 

William shared that his team encountered this issue when developing Braille Blaster. Does this make it too complicated to use the braille space all the time and then use a breaking/non-breaking space in addition? James pointed out that this would make the file size very large.

Matthew Horspool asked, “At what level is word breaking dealt with?” This may be an issue for the reading system. Can we tell the reading systems to treat Unicode spaces at word boundaries? How easy a task is this to do?

James agreed that it is a reading system issue, but it’s also an authoring issue. If any tool, reading or authoring, relies on standard components, such as a standard HTML viewer control, there could be problems. 

David Holladay asked, “What if, for space, we use two characters? The braille space and then something Unicode that is either extremely small or has no thickness whatsoever but has word breaking ability.” James said this would help minimize the size of the file.

William pointed out that we’re going to need non-breaking spaces, too. Sometimes the author will need this. Non-width space will increase file size, but William thinks this may be ok. Characters are not going to be the bulk of the file size anyway (tactile graphics will). 

Matthew shared his view that this is a Unicode problem. He suggested we use the Unicode braille space and then contact Unicode to tell them their braille spaces are causing problems for our "big international braille standard.” He added he wasn’t sure how long that may take or whether Unicode would be responsive to us.

James asked if anyone at DAISY has connections with Unicode to discuss this. George replied no.

William asked, “Would it be all right to start with this suggestion: using braille space for breaking spaces and then a braille space combined with non-breaking space for non-breaking spaces?” Then we can try to get this sorted with reading systems and/or Unicode. If that doesn’t work, we will have time to revise it.

George asked if we will be able to address this in the context of converting an EPUB using automated tools to eBraille. Will we have the capability to make this determination?

James says yes! The source text should use print spaces or non-breaking spaces. The braille translator will know what kind of space it should be.

William proposed we take this up on the mailing list and asked if there was a github issue about this yet. There is not, but James will put one in. 
Metadata

Riane said she was happy to wait to talk about this. Her thought is that we can base this off the sum of what is being done with EPUB. From there, we can look at braille specific things we want and wording for accessibility metadata terms with respect to braille. Riane will get use cases posted, and we can comment on them from there.

## CSS

Bert and William have emailed a bit on this topic. William asked if there is anyone who feels familiar enough with CSS to break the CSS ticket (Issue #65) down into smaller chunks that would be easier to comment on.

James mentioned he had issues navigating the table with his screen reader. 

George asked Bert if CSS can be based on language, e.g., could it choose a different formatting based on language? Bert replied yes, there is a special selector designed for this. If a language attribute is a root element (true of HTML), then you could use that as a root selector.

George asked, “So then you’d be using all the style sheets related to that language?”

Bert clarified that you could not select multiple style sheets for every language, but you can have rules based off a language. It’s a bit limited, but it’s possible.

William suggested we break this ticket down because of the volume of detail.  If we break it down, it will be easier to notice where we’re missing things. William will make a word document where he separates each ticket with a heading, send it to Bert for review, allow him to flag any misunderstandings, then pending his approval, William will make a series of tickets available on github.

James proposed making each row of the table its own ticket. William thinks each heading needs to be a ticket (automatic numbering, page-box model, etc.).

Bert asked how people will be able to make new suggestions that aren’t on this list yet. Will they just create a new github ticket? William said yes, they would make a new ticket. If they see an issue with the current proposal, they can comment. If they think something is misrepresented, they can make a new ticket. William will make a CSS label that can be applied so the tickets can be sorted for this topic.

Bert suggested calling the label “formatting requirements” instead of “CSS” since we aren’t sure whether we want to use CSS for formatting requirements. William will call the label “formatting requirements.” William will apply this label to Bert’s table. We will keep the table but will add these extra tickets to make discussion easier. William will have this document created before we meet next, even if he hasn’t put in all the tickets. 

## Tag Tickets

William was going to run through each of the tickets, but he will not in lieu of the shortened meeting. He listed the following issues: graphics, links, boxed material, emphasis, line numbers, page numbers, tables, lists, paragraphs, and headings. Are there any glaring issues that are missing? 
James proposed horizontal rules.

William said he was wondering about a generic, centered style. He suggested we could use a p style tag or a class = horizontal divider. James replied that sounds like a piece of centered text rather than a horizontal rule, which is a divider line. It might need its own specific tag.
James also asked William to add “input forms.” We talked a while ago about having fields you can fill in on a braille file. These will need tags if we intend to include them.

William asked if anyone knows this topic already and could volunteer to make a ticket. Otherwise, William will learn about it and make a ticket. Anyone who sees any mistakes in his assumptions can comment on that ticket.

Robert Jaquiss asked about footnotes, end notes, indexes, and glossaries. 

William responded that in the BANA region, all of these are covered by lists (almost everything is a paragraph or list). “List” tickets cover those topics. He didn’t mention footnotes, but at least for BANA, they are just another list. You could use an attribute of some kind, or a class, but then otherwise the tagging would just be a list.

Caryn Navy asked about tables of contents. Jen echoed this question. William says yes, and he will add a comment to the “List” ticket.

William recalled Svetlana mentioned footers and headers. He doesn’t know of anything that NEEDS a footer or a header. Do other braille regions need these? Or should running heads be treated as a header? If so, we would need a separate ticket specifically for headers and footers. 

James asked William to explain the difference between a header and a running head. William replied a running head and header would be the same. The issue is that you could do a header that is both a running head and the page numbers, whereas a running head could be treated separately from page numbers. Do we include all these as one thing? Print, braille page numbers, and the running head all go on same line in Australia and the UK. This is one way it could be handled in those braille regions; other braille regions could interpret those files the same way or according to their own standards.

Ashley Nashleanas asked if there is any reason to include page breaks in this formatting list.

William explained those are in the page number issue. In their work on the eBraille converter thus far, page numbers have been complicated. They will be for the spec, as well. James mentioned having separate topic-based meetings. Page numbers would be a great topic to meet about! They appear in different locations based on braille region, typically share space with other text, and a lot of dynamic reading systems do not want to display them.
Robert brought up footers. He referenced braille dictionaries – in BANA regions, you put the first and last words of the page in the footer. William said this is a reading system issue, but it is something we need to think about. Robert asked what would happen if you took the New World Dictionary of the American Language, the last braille dictionary produced that he knows of, and wanted to convert to EBRF? Data is now invalid if pages are not the same size. Are we going to constrain the size? William said no, we would want to convert it.

James mentioned that he has run into a similar issue in the UK. He suggested we would need some kind of tag or attribute to define attributes. Duxbury tags exist for doing this specific thing. We need to adopt something similar. At least, we need to allow the reading system to know there is a footer or that it needs to change the footer. James said they have these in the header in the UK, as well.

Jennifer suggested we add protected blank lines. These are used for breaks in thought, like stanzas in poetry. William suggested this be added to section break issue James added.

Caryn asked about line numbers in line numbered poetry. William says there is a ticket for line numbers, but there are still questions to be answered there.

William encouraged everyone to please check out github. No account necessary. 

# March 14, 2023

Present: See posted meeting attendee list

Agenda: Bert’s GitHub ticket RE formatting requirements [#65](https://github.com/daisy/ebraille/issues/65)

Bert: Has done this before with DAISY. Wants to make sure it works with CSS. This project has some similarities and differences with that. One difference is that embossing isn’t the main goal, so we may be able to consider dropping related formatting. Approach: configure everything. Some things weren’t covered by CSS, so they looked at extensions to CSS, etc. In the eBraille use case, it’s different... we aren’t having everything be handled by the author, but rather letting users format some of it.

David Holladay: Are we abandoning formatting for paper braille? He has experience with this area, and his group experienced problems. We may need to address different transcribing groups and types of documents when formatting headings and other aspects of documents. For example: If one formatting requires a blank line after and another requires one before, how do we prioritize these? How will we handle this in our structure?

Richard: While it’s desirable to cover both embossable and electronic formats, it’s his understanding that if push comes to shove we will need to forego the embossable.

James Bowden: Referred to an example in the UK where there may be competing rules; e.g., bulleted lists and nested bulleted lists.

Bert: This is part of what he’s addressing in his GitHub issue—competing formatting, the ability of the author and user to edit formatting. He’s used CSS for this in the past, but there are some cases where CSS won’t work. He thinks this group needs to decide whether to extend CSS, add extensions, or come up with other solutions to correctly format braille.

Matthew Horspool: Is there an option to ignore clauses before and/or after some instances of formatting in CSS?

Bert: Yes, CSS can do this. Requested that Matthew add a specific use case to the GitHub issue. He also requested that others add comments and add some examples to the table.

William: The table can be overwhelming, so instead of trying to understand the entire table, look for the areas that you’re familiar with and add use cases to those areas.

James Bowden: Thinks the CSS and HTML will both need to be modified. E.g., font definitions aren’t identified. But page numbers may require extensions since they may vary depending on if they’re print or braille.

Manfred: If we agree to work on this table, how do we continue that? Did Bert include all formatting use cases yet? (He attempted to.) Manfred suggested we go through the formatting use cases again and see if something is still missing. Bert agreed.

Bert: Has not considered all formatting options, including code-switching. He doesn’t believe you have to know CSS to be able to navigate/understand the use cases. You can ignore the CSS part of the table and focus on the requirements instead.

William: Is there anyone with braille expertise on the call who would be willing to go through the use cases and see if everything’s covered on the table? This would include taking into account more complicated braille issues and how we might be able to handle them. William will take care of the second part of this request. Jennifer Dunham said she’ll do it, and she can assist with William’s part too. James and William agree that there should be people from other countries represented in this effort.

David Holladay: Example is that someone from France should be represented, and he expects Germany and Russia may also have complicated formatting codes. Commented that the BANA rules are insane. E.g., why are attributions so complicated? Can we do something to address this complexity?

William: While we cannot do everything at once, we should basically just our best. He thinks that BANA’s complexity is a good thing, and he thinks it may be helpful in addressing the more complex formatting issues with our countries’ braille codes.

Ashley: Given the competing priorities and the fact that we cannot cover everything, how will we prioritize which issues to address first?

William: Yes, we can prioritize. Suggests the best we can do is focus on the expertise from countries that are currently represented in this group. When new countries join the effort, we can address their formatting issues then. Also, we need to focus on the issues that are most likely to come up (if, e.g., a user can handle something in a manual way, we may not need to do something about them in this effort).

Michal Tkacik: We are trying to identify the graphics in a certain way and to include info about BANA (e.g.) rules. Is there a way (manually? with code?) to manage the rules, given that there are so many different types of rule across the world? How will the file be printed? Will the digital file look the same as the embossed file?

William: Understands Michal’s point. He thinks it would be wise to have a “fixed version” of your braille so it’s obvious what the braille will look like on paper. He would like users to know what it will look like on BrailleBlaster, the Chameleon, etc. This is largely a problem for braille-producing software (such as BrailleBlaster and Duxbury). We’ll need to cover this area, so that it’s possible on the UI (user interface) side to look at the options.

Riane LaPaire: Agrees it’s up to the braille software. She would like to enlist the help from people in areas like math and science, to find out what their specific requirements might be.

William agrees. This would be nice, because it will allow them to be involved in this specific way rather than asking them to be involved with the entire effort.

Riane: Thinks they should be involved as early as possible.

William: Has heard concern from the field that this is going to be super complicated/overwhelming.

Reiner Delgado: He would like to help organize how Germany’s formatting rules can be addressed. He needs help accessing/understanding how to use the GitHub so he can look at the use cases. William will help him with this.

Bert: Suggested the author tools should have a preview function so the end user can see how the formatting will look.

Jennifer Sutton: Thinks we may need “exemplars” for transcribers and something else for reading systems. E.g., with one book you’d have one version for transcribers and one for reading systems. She will write this up in GitHub, because the group doesn’t fully understand what she’s referring to.

William: Thought it was a given that it would be possible for the writing system and reading system to work from the same set of rules, and that it would be clear that something was from the style that was used and the CSS that was associated with that style. Foresaw the transcriber not even needing to know that CSS was used; some may even be intimidated by it. He gave an example where transcribers need to deal with conflicting rules: Transcriber applies styles and maybe also applies override styles, and then the writing system goes behind and adjusts the CSS. A hypothetical example is that a style might says that “p” is for “paragraph,” and a class might say “blocked, no space”; that tells the reading system, “this is a blocked paragraph with no paragraph afterwards.” With classes you can get very granular in how a particular item should be treated.
 
George Kerschner: Base style is applied to the element, and then nuance is with the classes. You could have many classes associated with “paragraph.” Hopes the CSS will be available to reading systems and authoring tools. If the transcriber highlights a paragraph and wants to apply a style, they are using the same style the reading system is going to use. He wants to standardize the CSS, rather than require/allow an override option. Thinking about the automatic translation of, for example, ePUB into this format, the paragraph style for braille would be applied to this set of files. You wouldn’t get nuance, classes unless someone applied more detail. For example, a transcriber could add different classes, if necessary. Also gives you the navigation you need. Go to next paragraph or next heading, e.g. We need to see how the navigation is impacted by the braille formatting. Navigation and base formatting come from the semantics, and the class applies nuance.

William: Was thinking the same thing (though he said George said it better!). While the classes may differ depending on braille region, we need to come up with a common set of classes to use so that the reading system knows what is wanted regardless of that region.

James Bowden: Agrees and disagrees. Brilliant from George—semantics comes from the HTML and the layout comes from the CSS. Disagrees that we need a standard set of classes. We need a standard set of HTML semantics, and a standard CSS vocabulary. Class names are irrelevant in some respects. Referred to a use case he added early on that says in an ideal world, you’d apply your styles in exactly the same way and save as eBraille. All the styles are linked to the HTML, the CSS, and the classes they represent. It will appear on the screen, braille display, and printed page exactly the same way. The magic is in the style.

Bert: This is the ideal world. CSS is very strict about how it should look. The difficulty is in the formatting that will be done by the reading system. There’s no easy way for how the reading system should handle, e.g., the page numbering. You’ll need reference implementation or test suite.

William: Asked those who are or who know transcribers to try to think of use cases related to the different styles, where we need context, where things are going to get muddled, where CSS is going to have the most challenges. Not all of this will be this group’s problem to solve—some of this may fall to Duxbury and BrailleBlaster and other transcription programs, but it’s good to be mindful.

Avneesh: Would like someone to add an issue to the GitHub about the HTML markup requirements.

William: Had hoped we could cover that today, but we ran out of time. Will send an email asking for a volunteer to start making a list of the things we need to represent in braille (paragraphs, blocked paragraphs, multi-level lists, etc.) and how that will be represented in HTML and sets of classes.


# February 14, 2023
## Agenda
* Housekeeping
* Discussion of challenges related to interactivity
* Discussion of using CSS for formatting
* Overview of timeline
* eBraille Summit at CSUN

## Challenges Related to Interactivity
Interactivity has been tried before. It may delay us to try to get everything into version 1 of the new file format. Questions - What level of interactivity should we aim for? What may be too much for the first version? 

Avneesh said EPUB has been struggling with interactivity for 15+ years. We need to settle on basic standard, and additional hopes can be identified later. Matt Garrish affirmed Avneesh’s point about the complexity of interactivity, including privacy and security concerns. This is a large problem that may be better for later iterations.

Question - Is there a level of interactivity that is simpler? Or is it all prohibitively complex?

Matt Garrish said it may not be able to be simplified. We could disable external APIs to prevent reading systems from going outside of the document. There could be problems with modifying the document, and all of this is complicated by any script being available. Even with limiting the most basic scripting to within the document itself, there will still be challenges. Avneesh clarified that it’s not that we should avoid interactivity, but we should get the basic standard going first.

James asked if we can we define interactivity. What does it mean to interact? Static HTML? Script engines? Ability to send post-data? Do we just mean links in a document?

Avneesh replied no, it is about changing the document. We will need a scripting engine on the reading device. James pointed out that we want this to be used by the maximum number of hardware devices, including those with limited resources. Scripting engines raise the bar for reading devices.

Manfred talked about the challenges of using EPUB books with JavaScript added; there was almost no app that could handle it. What if we made the file format look interactive but not actually be “interactive”? Like a link within the document. There could be several levels.

Matt explained that scripting and forms are what we mean by interactivity. These will not develop organically. The two main sections are HTML specs and scripting. These cause the most issues with EPUBs. 

William prefaced that these features may not need to be in version 1, but he pointed out that in North America, you can present the same table in several ways on a display. The reading system would interpret markup and present in one of four ways. Would that be too complicated to be included in version 1? Also, there are consumable materials, like a form with fillable fields, where the student could type their own braille into the document. Would either of these things be too complicated?

Matt replied that scripting is an authoring issue, not a reading system one. The problem is the reading system may not understand things like when to refresh the content or repagination. Content can disappear if the page grows too big because the reading system isn’t repaginating everything. If we can spec it out, and it’s something the reading system is intended to handle, that’s ok. If we’re relying on a scripting engine, the interaction between the two is where problems happen. Not sure about injecting braille into the document, but if the reading system is responsible (not Javascript), it’s reasonable to investigate this for version 1.

James pointed out that there is a specific use-case for tables, so that needs to be in version 1. In spec: Use-cases for navigation links, graphics (zoom in, zoom out, rotate, transform), all kinds of interactivity. Changing the document and filling out forms are not in the use-cases. William asked if there are use-cases we could think of that we’d want to be aware of, even if not for version 1, that we should be aware of for this level of interactivity. 

James talked about use-cases for navigation including links. Graphics are a topic which comes up a lot, e.g., zoom in, zoom out, rotate, apply some kind of transform to see the edges more clearly. Where this problem is clear is changing the document and forms. James mentioned pressing a button or link, and the answer appears (show/hide). William recalled we already have show/hide. Wouldn’t this be on the reading system? It must be marked somehow. Something to think about. We don’t have anything for consumable materials – need a use-case for this. William can add this as medium priority.

James asked William to define consumable. William explained it is braille designed for students to add their braille to it, interactive forms.

Robert Jaquiss expressed that for tactile graphics, this might be really hard to reflow. Not sure if that’s even possible. Scroll left and right maybe, but how could it change to fit a different braille display?

William replied that this is a good question about a complicated problem. Those problems will be on the reading system, so in the eBraille file, we would point to the image (SVG). There is a way in HTML to display images, and we could use that method, and then it’s on the reading system. We could have a system in place for how the graphic can be shown to the user, potentially edited, maybe edited for embossers. Editing for a refreshable display is easier. User can zoom or transform on a refreshable display. William was thinking these problems would be on the reading system. 

Robert identified a potential problem with mathematics; if you’re showing how to multiply, and the product is down the page somewhere, rearranging the relationship of all that might not make sense. Inclined to believe there needs to be something that cues the user not to reformat.
 
James discussed preformatted tags in HTML, used for all sorts of specifically laid out braille. These are a cue to not reformat specifically laid out information like math or music.

William added this would also include non-breaking spaces. James has entered a use-case for this. Non-breaking spaces would be good for keeping items together on the same line.

Manfred pointed out that when we start including scripting, this is where it will get complicated. That should not be the focus of our standard right now.

Richard clarified interactivity in terms of following links is included. Features of the reading system representing something like a table is also included. Interactivity in terms of scripting is out of scope for version 1. But what about consumables?

Avneesh answered if the reading system has the mechanism for understanding the form, that’s in scope. If we need a scripting engine, that’d be out of scope.

William suggested we could try to create a file type that is robust enough that different reading systems can have different levels of support. More sophisticated features for more sophisticated systems. Then the market will decide which reading systems are preferable. Avneesh asked if the term “interactivity” is causing confusion. We should say “scripting” is out of scope for version 1.

Ashley Nashleanas worried that there could be a disconnect for students that have varying levels of hardware.

James asked what would you do if you wanted to emboss a scripted document? What about show/hide when you emboss it? There has to be acceptances that in embossing, no script has to be the norm.

Ashley replied that it is more inclusive in that way. If you emboss, you don’t fill it out anyway. If it’s eBraille, we’re trying to get it to the point where you can fill it out. Allows more to be done with eBraille, making that file-format-dependent scheme. It would allow us or developers to do more to get eBraille where it needs to be if we focus on having variable file formats.

Richard agreed, analog through to digital. It’s good to test whether we’re creating something that isn’t equitable, but we’re not building for the lowest common denominator.

Bill from Dancing Dots said it would be helpful to him if William could give examples of what you’re calling “reading systems” William gave single line braille display as an example or software like Duxbury. Our role would be marking up the material so that the document creation process is supported. It gives options based on what reading system is available.
 
Bill thanked William and said it was helpful to make it concrete. He was thinking of software applications, not hardware as limitation. To zoom out, we’re trying to figure out how to package the content and label in a way that software application or specific hardware could make decisions about what they can show you and what they can’t. William agrees.

Sara Larkin asked if there is there any consideration around teacher-made materials. We see a lot of teachers who create materials last minute, and while we don’t want to encourage that, it is realistic. Is there any consideration of what teachers are using to create these materials?

James said yes. There is a use-case that says new format should be effectively a “Save As” or “Export” option from braille translation software. Word or pdf won’t touch eBRF at all.

William explained as long as the user has something that can identify objects in the text, the workflow for transcriber won’t change much. There will be new considerations like adding links, but the main changes are happening in the background (meta data, markup, etc). 

## Formatting and CSS (Cascading Style Sheet)

As we transition to a new topic, anything you didn’t get a chance to say, please put it on the mailing list.

William pointed out through email that there is confusion whether we’ve settled on HTML or xHTML which would allow us to use CSS. William thought this was a settled issue (from when we were working on technical analysis document), but others were less clear on whether this was decided for version 1. Our plan is to fall back on DAISY pipeline (DTBooks) if necessary.

If we do use HTML or xHTML, we can use CSS. HTML would be the text and mark-up related to the text. CSS would be how that material gets displayed. CSS makes the text pretty. When you open a modern webpage and everything looks nice, CSS manages elements like spacing.

Avneesh identified that exporting the style sheet as a limitation of CSS.

Matt Garrish explained that similar to scripting, there will be issues. We are increasing complexity by adding additional layers. But for CSS, it’s essential. Bert would know how this will impact embossing (but had to leave the call early).

Avneesh said when we use CSS, this is something that comes by default because this is the tech that has been used for decades. Our suggestion is that for formatting requirements, we should start on CSS and achieve what we can. Use this as far as we can.

Charles added in regard to CSS, you use it so you do not have to style directly in the HTML, which is frowned upon. If you need to override a certain stylesheet because your reading system can't handle X, Y, or Z, you can use that stylesheet instead. You can have multiple stylesheets for different needs.

James asked do we have a reference list of HTML terms we’re looking at or CSS attributes we’re looking at? Do they cater to everything we want to do for braille?

Avneesh suggested we list formatting requirements we want to achieve. James agreed. All the attributes and styles we’ll need to create beautiful braille.
William pointed out that those formatting requirements will differ by braille region. We need to align this as much as we can, but how much will separation matter? 

James explained this is where CSS comes in. For top-level heading in Ghana, several blank lines are required. In UK, not so. Can we do blank lines? Have we got all the capabilities we need?

William said some material may need to be kept to a single page if possible. We need blank lines.

Tina asked if a teacher used Duxbury and formatted with blank lines, etc., would that formatting be retained? What about existing transcribed files? If they export it to eBRF, would that formatting be retained? 

David Holladay replied we would assume that the starting point would be a good DXB file, but if we had to take a braille formatted file, the approach would be to recognize file as element within its own style (BANA, British, etc.). We mark this as “major level heading” and then rendered into eBraille.

William added if you had original file (like DXP or BrailleBlaster file), you already have the markup anyway. Keeping the formatting for eBraille is fairly easy. There is not as much guesswork involved. For a braille file, you’d need to know if your audience was BANA, British, etc. and then you could use that to tag the file appropriately. If they did not mark an element appropriately, like marking heading as “center text” instead of “heading 1,” you would still be able to retain the centered text with blank lines above and below. 

Tkacik suggested maybe in this case it would be helpful to to have a setting for eBraille where the braille display will show what the file will look like embossed. In Duxbury, if you make a heading style, the braille display jumps over it. The reading system should have a feature that will show the text exactly as it would appear on the embosser.

James explained the reason you can’t see the blank lines in Duxbury is because of the screen reader settings. If you use your panning buttons on the braille display, it shows blank lines. There should be a mode in the reading system to show the markup. 

Svetlana asked if James meant like the coded view in Duxbury.

James replied no, more like Humanware braille displays. He doesn’t think we need to get that complicated and could instead use some agreed upon facsimile. All of this is up for grabs, and we need to agree to standardize it. The default would be to lay it out as if it would be embossed, and then there would be a setting to show markup. Svetlana agrees.

William said this could be useful as a reading system use-case. We provide the markup, and they provide the different views. We may not even need to standardize the way markup is displayed. Maybe show it as HTML if the reading system is able. James may have entered a use-case to this effect but if he has not, he will enter a new one. 

Manfred completely supports CSS and added it is the only thing that makes sense. Can we have requirements for reading systems?

William thanked him for bringing us back to CSS and list of necessary formatting options. Any suggestions for how we can best work on this list? Put first attempt in as an issue, then all can comment and discuss. Once we’re all happy with the list, we can move it to the Wiki.

James thought we need two issues – one for CSS, one for document elements we need. There is a use-case for showing the document elements. William agrees there should be two use-cases. Anyone want to volunteer for CSS aspect?

Manfred volunteered Bert in absentia. He may have an existing list that we can use as a starting point. 

Jennifer stated she cannot volunteer to do CSS because she does not know CSS. However, per document elements, what would we want to do? Look at a basic W3C HTML element list? Make a table that lines up that list with use-cases?

William interjected that there is not enough time to get into document elements today, but he has some thoughts that could be a good starting point. William will reach out to Bert.

Final agenda item – if you are going to CSUN, there will be an eBraille Summit. Please fill out the form. William has shared the link in this chat and will send to eBraille list.

This is just to get a headcount for food and things. No strict attendance. William will email the location at a later date. Notes will be posted soon. Conversation will be continued through GitHub.

# 2023-1-10 eBraille Working Group Meeting Notes
10 January 2023

Present: Richard Orme, Ryan Hunsaker, Tkáčik Michal, Manfred Muchenberger, Marty McKenzie, Judy Dixon, William Freeman, Avneesh Singh, Kim Charlson, Anja Lehmann, Jennifer Sutton, Mike Paciello, John Ylioja, Danielle Montour, Jen Goulden, Lara Kirwan, Jennifer Dunnam, Reiner Delgado, Charles LaPierre, Susan Osterhaus, Joshua Miele, Basile Mignonneau, Francisco J. Martínez Calvo, Svetlana Vasilyeva, George Kerscher, Tina Herzberg, Matthew Horspool, Nicole Gaines, James Bowden, Caryn Navy, Sile O'Modhrain, David Holiday, Bert, Jen Tennison, Jenna Gorlewicz, Robert

## Agenda
* Housekeeping
* Further Discussion of MVP
* Breaking Down and Elaborating Use Cases
* Questions

## Housekeeping
Meeting is being recorded.
William needs to approve notes for one more meeting.
Remember to say your name before you speak.

## MVP
[Issue #41](https://github.com/daisy/ebraille/issues/41) 
Top-level item
Navigation
Semantic markup
formatting 
tactile graphics
metadata
encoding
implemented at launch
Authoring tools (Duxbury and BrailleBlaster)
Reading solutions – want at least two.

Today’s meeting will be to discuss the use cases from last time and to review the minimum viable product (MVP). William has added examples to expand the use cases. William asked for feedback on expanding the use cases so that the consortium can better work on them independently between meetings. Last week’s notes will be posted shortly.

MVP is in GitHub as issue 41. One more week of review, and then we’ll move the finalized version to the wiki. Any other thoughts? Has everyone seen it? William explained that it is a nested list and reviewed the sections: navigation, semantic mark-up, formatting, tactile graphics, metadata, encoding, and implemented at launch. This includes two authoring tools, i.e., software that can be used to make valid eBraille files (like Duxbury and BrailleBlaster), one validator to ensure eBraille file meets standards of specifications, and two reading solutions used to read eBraille files. More reading solutions would be great, but two at minimum. George suggested one authoring tool should be conversion from ePUB. Richard asked that we leave the authoring tools open for the time being. James noted that these tools can already take ePUB as an input format or the ePUB can be converted to an intermediate format. George asked that we consider a tool that bypasses the need for human intervention. Manfred said it would be a good idea to have two tools, perhaps including the DAISY pipeline. William mentioned that Duxbury and APH have committed to supporting this file type. APH is also working on a conversion tool to convert brf to eBraille file. We will have several options.

David Holiday has made a commitment to work on a similar conversion tool for his company. 

Tina Herzberg asked if eBraille will work with NIMAS files. William replied that it should work. Automatic conversion is efficient, but you miss some edge cases. Each file will be different, and some will be easier than others. There may be challenges with converting technical material automatically. At this point, we may need human intervention to get a high-quality technical braille file. Tina asked that we use NIMAS files in our testing.
Avneesh reminded the group that we are at the principal stage. We should discuss details about NIMAS to eBraille conversion at a later stage. These should be under a different heading like “success criteria.” When we have met the success criteria, we are successful in creating the MVP.

William asked if there is anything else about the MVP before the group transitions to use cases. We are close to finalizing the MVP (us agreeing on our goal for the minimum viable product), but we are also expanding and working on our use cases.

## Breaking Down Use Cases
William has tried to put in some issues to illustrate ideas. Use case #44 is an expansion on the implications of use case #11 (opening files quickly). Once you’re breaking the file into multiple volumes, you need some way of bundling the information together. By making a specific use case, we are making it clear that this will be something we need to include. A feature like a spine may seem self-evident, but it is still worthwhile for all of us to be on the same page.

Avneesh clarified that we are trying to provide a reading order rather than a spine, which is specific to ePUB. It is better to stay at the conceptual level. William will update the verbiage.

James brought up that, regarding mixed text and graphics, some hardware is limited in that it can only display lines of text OR lines of graphics. Presumably APH’s Monarch can display both at once. Not all hardware will be capable of that. Does this need to be captured in the metadata? If so, it needs to be a use case. Normally the diagram would have to be separate.
 
Josh Meely expounded that we need to consider what happens on a device with no capability to display graphics. We still need these files to be able to function  in some capacity (“graceful failure mode”). Most graphics contain labels. We are still figuring out what format of graphics we will use (he hopes it will be SVG-like). The relevant question is, how will we associate a graphic with text? We may want to consider a structure that associates a graphic with accompanying text—like a control label. If using a legacy braille device, then the user still needs to know what graphic is being referenced, perhaps for a separate tactile graphics resource. James asked if we need any additional metadata to capture this. Jennifer Sutton and Daniella say yes.

Jennifer asked if we have talked about the mechanism for graphics and textual association. James said we have not addressed a mixed page. Jennifer asked if there is a mechanism already in ePUB for this. 

George described DAISY’s new publication on extended descriptions. There is an HTML details element associated with each graphic, which can be expanded or collapsed. This also supports mark-up, including table mark-up. Then there is a caption (figure>image>extended description>inside details>alt text>caption). Does this encapsulate what we’re trying to do? Is this sufficient metadata?

Reiner referenced the Opticom, which allows the user to explore the graphic area by area for single-line braille displays. Would this be an option that could be provided by our file format? For mixed pages (text and graphics), these could be divided into columns, which could be selected by the user or the display. William encouraged the discussion to remain focused on the file type rather than on reading systems. We want to ensure there is enough data that the reading systems will have options. Please review the use cases and add examples for reading systems.

Avneesh asked James to submit a use case pertaining to the association between text and image. He reiterated George’s point that we settled on HTML, which already provides many of these kinds of features that we will want to incorporate. We can have a parent figure element that combines text with images. Once we have granular use cases, we can determine which use cases can be resolved with existing HTML specifications. 

Manfred proposed that placing images inside text would be part of the reading order, which would be handled by the reading system. 

James asked if links may be able to reach content outside of its package in a separate eBraille file. For example, there may be an index with a list of books, each of which is a separate file. Do we need to support a link to a separate file? William agreed this would come up but expressed uncertainty about priorities. William asked James to add this as a use case, and we can address this on GitHub.

Jennifer Sutton asked if we should add both James’ and Manfred’s suggestions about metadata and reading order so that we can choose which approach to take further down the line. Avneesh said we should document the functionality we want to achieve; the mechanism can be chosen when we nail down the technical specification. William encouraged the group to not stress about whether their use case examples were focused on function and to submit them anyway. 

Josh asked about encoding and embedding braille tables in the files. For example, is it possible to specify a braille representation or braille character set for an individual file? James said that they plan to encode text as UNICODE, but the advantage of Josh’s idea is that you could map ASCII characters to other characters and then encode the entire file. This would result in a much smaller file size, but would require more work in rendering the file. 

William said they have discussed the advantages of ASCII vs UNICODE, and at that time, it was decided to not dilute UNICODE support by also trying to support ASCII. Josh clarified that his question was whether specific dot mappings can be encapsulated in a file. Would it be possible to incorporate metadata into the file that specified when you see a Unicode or ASCII character, we actually want to represent it as certain dots? James replied that is what Unicode is, so there is no need for mapping. The mapping is required only for ASCII.

Danielle expressed curiosity about dot arrays, particularly for folks reading micro-braille or jumbo-braille internationally. Have we put thought into the differences in spacing between braille codes? William asked Danielle to submit this as a reading-system use case. If we organize the blocks of text using mark-up, the spacing should not be an issue, but it would be good to have a use case representing micro- and jumbo-braille.

William asked if anyone needed clarification on cooperating on use cases. He invited everyone to submit questions by email if they don’t want to ask publicly. Also, Avneesh can add you to the GitHub group (link: https://github.com/daisy/ebraille/issues), so you may submit your own use cases. Please submit any ideas without too much concern whether they make good use cases.

APH would like to organize an eBraille summit at CSUN in California in March 2023. William needs to finalize this with budget decision-makers. Once that is finalized, William will share information with the mailing list. There are general sessions Tuesday through Friday. Out of concern for the hotel block, do we know when this session will be? William does not, but he will have an answer shortly. Richard mentioned that members of DAISY Consortium (some not on the call) will be in attendance at CSUN and asked if they could organize either a social gathering of this group or a brainstorm meeting. William suggested they do both. The March 14 meeting will overlap with this. They will finalize this at the next meeting.

Mark, who is on the board for CSUN, offered to help get rooms for the group to meet. Richard asked if the plan would be to meet at 7:00 a.m. in California at our regular meeting time and hold a hybrid meeting, and to additionally organize a social event. William said yes. Robert will be attending CTEBVI in April in San Francisco and suggested this would be another good opportunity to meet. William is presenting there, so he will look into this. 

## Next working group meetings
14 February 2023

14 March is during CSUN. If you're at CSUN, the meeting will be at 7 am PST with the eBraille working group, others, plus a social event later. Social event will allow for discussion of ideas.

Robert: CTEBVI (transcriber/teacher conference with focus on teachers) is in April in San Francisco. William is presenting there on eBraille. Wants their input on this initiative.

Richard: May 10 in Washington DC.