Meeting notes will be added to this wiki page. New meetings will always be an h1.


# August 13, 2024

## Attendance:

Willow Free, Jennifer Wenzel, Sarah Welch, Thomas Simpson,  James Bowden, Edwin Wong, Nicole Gaines, Jen Goulden, Matt Garrish, Matthew Horspool, Bert, Deborah Ting, John Ylioja, Francisco Martínez, 
Dan Gardner, Robert Jaquiss Steve Noble Svetlana Vasilyeva, Jennifer Dunnam, Anja Lehmann

## notes:

WF:  should make example a short demonstration of concept enough braille to make the point keep it short with that style should be uncontracted braille  

Bert: maybe should be in English then braille code should not matter

WF: idea of eBraille is limited amount of styles in principle want represent as many kinds of braille formatting this makes buffet for creating own CSS

Bert: document explains CSS  features what need to use s they need to use

WF: media queries section 2.1. The idea is  you can match what the ebraille document is doing to the hardware that is trying to do it.   
2.2-2.5 which are about spacing and indenting is majority of braille formatting

### section 2.2

Starts with blank lines after paragraphs then into indentations 

JB: How do you force blank lines? Is this example that is missing? 

WF: Would need to specifically say need a blank there so will note multiple blank lines example needed

Bert: tried to make document not as technical so all should let him know what missing

WF: too many examples might be confusing, don’t have to figure all of this out today

Indentation: first line indenting in paragraphs block paragraphs and nested lists

JB: maybe different examples should be subheadings so not so hard to find
 
WF: can work on this so easier to navigate document 

### Section 2.4

WF: need examples have example of table of contents but no dot indicators

JB and SV: dot indicators are used, JB will look into example he may have thought 

### Section 2.5

needs example of increased line spacing like children’s books like making books for beginners
see need for examples for word spacing, do we need examples for letter spacing?
Lot of questions around spacing

JB: Maybe need letter spacing for word search or sudoku puzzles

JG: are some guidelines for puzzles like this, is this just on fringe?

JD: usually transcribers doing these so maybe don’t need examples for this

WF: will be kind of like other spacing do have preformatted option more give examples for things like this don’t need as many preformatted options 

### Section 2.6

WF: white space handling does have issue like example for keeping white space 

JB: has example in Wiki bar over bar music formatting 

WF: also has matrix example

### Section 2.7 wrapping and breaking text

WF: Need example Unicode line breaking properties 

JB: if split word at hyphenation point could be different rules for how characters used like in staff-room would be differences in how can use double f

WF: was thinking of optional hyphen for headings like if had centered item don’t know size of user screen could put in optional hyphen so centered heading could align properly 

JB: that is conditional line break not hyphenation

WF: maybe this outside scope of ebraille

JB: up-to-the-minute would be in scope

WF: don’t think these are things need to do in CSS can do them with character

JB: is soft hyphen character allowed?

WF: soft hyphen and no-break space characters allowed 

JB: want have no-break space for something like section 3

WF: maybe this could be in main spec because can use character  

Bert: maybe this not in tagging best practices maybe is a formatting issue

WF: has been thinking of styling best practices as way to show people how to make CSS but maybe it is more for styling a document so maybe need more of these coding things

Bert: wide space also similar can control properties of spacing with CSS or with Unicode character maybe should keep everything together

WF: will note that soft hyphen and no=break space don’t have to have CSS but maybe should be included

JB: staff-room would be example of problem word; responsibilities would be good word no problem when breaking long web addresses liner math equations so might need to break 

JB: example for choosing hyphen character would be for web address 

## Section 2.8 page break forcing

JB: something like title page then page break then contents or contents then break then first chapter

JG: sometimes need force with tables

JB: that’s a conditional page break

JB: thinking contents to chapter 1 is always a page break at end of chapter in Britain have horizontal line markers they shouldn’t be on line 1 of a page come at end of chapter 
WF: this is “keep with next” situation and need examples of those too headings also a very clean way to use keep with next

WF: BANA also has examples of text shouldn’t be n line 1

JD: also attributions

WF: avoiding page break which is keep together

JB: this would be like table example

WF: don’t want split table if can avoid

### Other Needed Examples

WF: Also need example avoiding orphan or widow lines like one line of paragraph being on a page
Also need example of column layout

RJ: maybe need this for computer code like C program

WF: could have word lists lot of examples for this

JB: in coding don’t want an end as orphan line kind of like don’t want single line of end on new page would move so hae two lines on a page this like orphan or widow lines

## Section 2.9

WF: borders and lines need example of shrinking content to fit in a border

Bert: thinking about having line under box don’t want it go past so like German headings can pull from example brf’s

WF: looking for braille example horizontal end markers

JB: can provide if needed

WF: will send out action items to email list people can reply volunteering to take different ones she will take ones she will do
Looking for brf’s in uncontracted braille with enough braille to show what demonstrating don’t need page unless absolutely needed for what showing

JB and Bert agree border numbers need more explanation

JB: will provide example of box for Britain with certain strings of horizontal characters

WF: do have example of vertical box will point to the ones did not get to can figure them out in email next meeting Sept. 10 would like have best practices document released in September will need do some work via email to meet that goal

JB: where should he send examples

WF: could use mailing list probably this best use zipped folder make file titles clear for examples could just do as a document put multiple examples in zipped folder

SV: using email list is preferred

# July 16, 2024

## Attendance:

Caryn Navy, Edwin Wong, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jennifer Wenzel, Jmegginson, John Ylioja, Matt Garrish, Nicole Gaines, OsterhausS, Robert S. Jaquiss, Sarah Welch, Svetlana Vasilyeva, Willow Free

## Notes:

### Issues in GitHub

Each braille region doing their own CSS document. The best practices document provides an overview

GK – CSS is localization. We have a us bana version, then people localize their own. Like French for France. Localizations would be a different default CSS. Choose the one closest to your region’s rules to get started on your localization. Would items like Duxbury and braille blaster respect the CSS?

Wf – for braille blaster, the CSS is something to package with the file when display it. reading systems can also take advantage of the CSS files. For example, you can have different files available on device, user choose what version they want, like French. 

JB – defaults. Are they declared at all? If people don’t use defaults can lead to disaster. Thought we agreed to use uncontracted braille in examples to make it easier for non-English speakers

Wf – will look into. 

Jb – thought we agreed on uncontracted. 

Wf – it doesn’t matter what braille is within the cells, but how it is laid out – for the example document. Not sure how defaults work with CSS. 
Mg – user region defaults styles supplied. 

Jb – we want an ebraille file to come out correctly, want to define defaults so people do not start guessing for example would not want people adding blank lines before indented paragraphs

Gk – in the CSS – would you not have the default for all the common elements?

Jb – let’s assume the example in indentation, any sighted person designing a reading agent may erroneously conclude that we want a blank line by defaults before every paragraph. Define all common tags so the reading agents do the right thing. 

Gk – we want to set the defaults for everything, and then additional CSS rules are applied if you want it to be different.
 
Jb – that’s right. We need to document in the CSS document. 

Wf – CSS is “buffet” document. At the end of the day – if you are making a CSS file, you should know CSS and the braille rules for the region you are making it for. 

Jb – we need to define default so we can prevent erroneous results. 

JG – think this will work most of the time. Think we do need to keep in mind that some people will be trying to make files that do not know braille basics. 

MG – think we are trying to push the work we are doing for the regional braille up a bit. Don’t know if that works. Our idea is that the default regional styles and then work from there. built in cascade CSS. Might wind up causing other problems. 

Gk – so the user agent default styles would only be applied if no CSS is in the publication. This also raises the question. Braille blaster is going to do what it has been doing forever. Will you pre-format everything? 

Wf – when the user is workingin Braille blaster, braille is formatting the way they want it. CSS generated when file is saved. 

Gk – wont Duxbury and braille blaster have their CSS package that they use for the United States and wouldn’t the CSS from these 2 be identical. 

Wf – no one is required to use the CSS best practices

JB – I would guess they would not be identical. Style names may change and be different between the different places.
 
Wf – This speculation beyond scope of this working group. included a better link for viewing the document. People can provide feedback on mailing list or create issues in GitHub

Jb – music example in the CSS document?

Wf – not currently. Something discussed in the editor’s call – can have too many examples where document is difficult to read. Can put additional examples in appendix. Like special math examples. 

Jb – a version number is included in the metadata, in the dc code format

WF: meeting on 07/30 may be cancelled  unless more topics come up on mailing list

# June 25, 2024

## Attendance:

Anja Lehmann, Avneesh Singh, Bert, Caryn Navy, Charles LaPierre, Christian Egli, Doug Schepers, Edwin Wong, Francisco Martínez, George Kerscher, James Bowden, Jen Goulden, Jenifer Wenzel, Jennifer Dunnam, Jmegginson, John Ylioja, Matt Garrish, Melanie Romer Noel, Nicole Gaines, Richard Orme, Robert S. Jaquiss, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Willow Free

## Notes:

WF: We have talked about packaging format and file extension first draft complete need formal resolution going with Epub packaging format. Wants to make sure everyone in agreement before publishing. First file is MimeType like in Epub

AS: Checking if anyone has objections, if not can launch formal resolution

JB: This only affects authoring creation software, not players?

AS: Matt Garrish had good idea that reading systems should not have to search for INF files in reading systems 

MG: Not an issue for reading system is more an authoring consideration is a zip file not complex for reading systems or authoring tools to handle

CLP: Document needs be compressed shows should open the ebraille file, not reject it because Mimetype is not just like EPUb reading systems should load

MG: Tested with reading systems so even though not officially part of EPUb does work

WF: Sounds like can proceed with this can put out this specification work on best practice documents metadata is moved into main spec will be bigger effort some people have been waiting to get more involved so now they can help with reviewing spec and testing so can go to final published version

### Metadata
#### Ticket 168

FM – replacing BRL created with BRL produce date this follows what Daisy does would be same thing with different name makes things clearer what field for conforms with what already being done. Separate what is in original and what is in reduced file.

CE – DC date. DTB source date. DC is standardized by Dublin Core.

FM: intention to separate original from produced file so thought DC tags more for original publication BRL tags more to produced material so thought could change produced tags to BRL

CE: looking at specifications for talking books they are very specific DC date publication date for talking book source date is when original print book published

FM – does not agree. Some things are mixed up. Wants fields more specific. Up to the group what to decide

CE – don’t know if these decisions were best when done, but useful if adhere to daily talking book specification.

WF – this would lead up to BRL produced date. Decisions do not have to be in stone. Can adapt as feedback comes in. Put some comments on the ticket. Use BRL produces date. Will add to best practices document and main specification

#### ticket 169 

We had a lot of discussion on how to handle referring back to the printed work. 

CE – agrees with ticket

NG – use DC source for original work

WF – if no objections, then will add a comment that this is agreed upon. We replace dc source as previously used and use for original source.

#### Ticket 170 dc creator with role attributes 

FM – another attribute can be used to specify the originator. Chance to use the dc creator for all possible authors? Matt also mentioned this need specify if person has role of is translator editor or something else could use DC creator for any author then attribute role like author or translator

WF – dc creator being used to designate author and contributors. 

Mg – when documents created, used bare minimum, dc creator can already be used in this way. is different way of adding information is using a property can be part of document package metadata this already exists not something needs be added

FM – does this means we need a control list of contributions?

Wf – quality does vary between transcribers. Can be good to have a record on who transcribed each piece. 

NG – to chime in. not confusion user on what metadata refers to accessible format versus original. Don’t mix tags, have separate.

WF – need a brl creator / brl transcriber?

NG – that is the direction I would go with it. brl prefaced element to make clear. Should not confuse user with what refers to original material.

Ce – would go along with that. This also aligns with talking book that has DTB narrator

WF: so could add BRL transcriber so can use other roles for original source 

FM: can add contributors for braille book

AS: maybe can provide examples of roles can get feedback about ideas for certain types of roles and names in different countries

MG: might want have some harmony in names like contributors vs. transcribers but some terms can come later

WF- maybe a place to use best practices document for these extra things. People can add things to the ticket

#### Ticket 171 DC identifier

WF - Should be made clear that DC identifier which is required by epub 3.3 should reference work being transcribed pointing to source document not braille transcription seems like have to have this to fulfill epub requirement. Will need something identify the ISBN. 

MG: just requires identifier to be specific to book producing so would be an identifier specific to this book doesn’t have to be ISBN created for braille book need specific identifier for book

CE: talking book has identifier for it is UUID

MG: lot of times people put in a number 1 in that field better if can use UUID make it unique ultimately is string of characters to identify the work

WF: can be about braille transcription this would align to what DT books does 

NG: DC source would be used for ISBN Is there an unambiguous schema to make sure identifiers unique? Might have multiple people making ebraille for same textbooks so needs be unique is this just for each agency to determine?

GK: this most useful when reading system brought in publication to make sure doesn’t already have it in its bookshelf are tools to generate random unique numbers but no real proposed schema real use case is for reading system

FM: if same book produced twice should go o DC source ISBN this more for reader could put acronym of Agency then number to make sure unique

NG – though we agreed that dc source would be used for the isbn

WF- correct. 

NG- is there an unambiguous schema that could be recommended for identify to ensure it is unique. Does this exist with dt book?

GK – tools out there to generate random numbers that end up being unique. Only a few hundred publications on a reading system, not millions

FM – go to ISBN of original publication to help avoid producing the same book twice. Can use an acronym of your organization before to help prevent duplicates. 

NG - ISBN but with origination tag after that

JB – RNIB underscore then the ISBN

WF – dc source available for the ISBN. Dc identifier with suggestions in the best practices. Will come down to creation tools. Will be up to publisher houses to enforce.

JB – can do validation on that. Prevent junk numbers by requiring specific format.

AS – this may trigger a larger discussion. 

WF – will need tickets for individual issues for discussion

### Emails from Christian: 

CE: need DC Date to align with talking books DC Date would be date of ebraille production DC type don’t need because would be ebraille coverage could be used for if partial or complete transcription BRF source date would be publication of print book source publisher would also be for print book don’t maybe need revision date which is used in talking books

WF: do have DC Rights like further reproduction or distribution in other than accessible format prohibited” this one example. Ultimately would need make issues for individual changes then discussion on those especially where requiring something 

FM: agrees can’t make decision on all of this now tickets work well for discussion

WF: people now aware Christian can make issues can group some together

Next email questions

CE: not sure why have metadata regarding tactile graphics

WF: would be way reading system knows have tactile graphic so if display or embosser can’t handle would know right away without reviewing whole file to let people know would help user if know can’t use them

FM: could also recommend best device to handle a file to a user

WF: dot number not clearer than dots just longer so could change to dot

FM: can we use cell not dots?

WF: cell type would be clear Christian will make tickets for any remaining issues

### CSS best practices file

Bert has done a lot of work should familiarize yourself with what document trying to do especially if know braille well should see what might be missing. Needs to be more generalized because is region specific tags may be specific but will be general so can use it for documents in any region

CE: timeline on spec?

WF: trying get it published in July what is Matt thinking?

MG: close, need to get packaging and metadata then review on CSS maybe mid to late July should get draft

WF: Next meetings would be July 16 and 30 will send out invites

# March 26, 2024

## Attendance:

Avneesh Singh, Caryn Navy, Charles LaPierre, Christian Egli, Edwin Wong, George Kerscher, James Bowden, Jennifer Wenzel, Jmeggingson, John Ylioja, Matt Garrish, Matthew Horspool, Michael Ryan Hunsaker, Nicole Gaines, Robert S. Jaquiss, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Willow Free

## Notes:

AS – want to future proof as much as possible. Looing at EPUB. Zip with extra caveats and constraints. Have many capabilities of daisy. And has much od html 5 standard. 

MG – still need full epub structure. Will we have full epub file set?

GK – what is the container?

MG – must be the container file that gives path to the file. What reading systems look for to discover publication.
 
JB - concerned that we have different metadata than a standard epub. Do we need to change the way it is named?

MG - epub has a minimal set of metadata required. Can put anything you want in. 

JB – what to allow? Discourage?

MG - all per preference. Structure within epub is up t the author. 

CE - if we deiced to use the epub file set in the standard. Then we haven’t decided on the packaging formatting, like zipping it. what do we gain by not zipping this like a standard epub? 

AS - to make it more navigable friendly.

Wf – any objection to using the epub file set? Can use existing validator. Should be easier for support. And have browser support relatively easy.
 
JB – need to specify that based on epub 3

WF – one of the ideas discussed for the browser – put the file in the root so that users can find easily.

MH - people used to only having one type of file to open. 

Jb – system would work out what file to open

AS – are you coming from a brf file? 

Mh - sounds like unzipping files is not CPU intensive

Wf – this approach gives us the best path to quick support

Wf – low-cost braille displays – the makers may need a separate converter to go to the lower standard. 

Wf – how do folks feel about the epub file structure

Sv – what about braille translation software?

Clp – something in w3c when voting on issues that come up. 

WF - sounds like everyone in favor or neutral of using the epub

Exploded versus simple versus epub. On the agenda next. 

As – exploded is not for distribution. For server. Exploded will be there by default. 

Jb - would vote for a simple zip with an ebrf extension.

# March 12, 2024

## Attendance:

Avneesh Singh, Caryn Navy, Charles LaPierre, Christian Egli, Dan Gardner, Doug Schepers, Edwin Wong, Francisco Martínez, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jennifer Wenzel, Jmegginson, John Ylioja, Manfred Muchenberger, Matt Garrish, Matthew Horspool, Melanie Romer Noel, Nicole Gaines, Richard Orme, Robert S. Jaquiss, Sarah Welch, Steve Noble, Svetlana Vasilyeva, Willow Free

## Notes:

### Documents Discussion

Continuing discussion on documents. These documents will help us make a lot of other decisions.

Robert J – strong suggest whatever we do, we pick a format that is going to be useable for as long as we can. Would help put off needing to translate documents into new thing

Willow F – balancing act of future proofing and barrier for entry to file type

James B – strongly suggests that we need more feedback from manufacturers as they will need to support this. Particularly those with not off the shelf browsers

Willow F – browser support is great for desktops and phones. Not great for braille displays and embossers. Think epub makes more sense. A lot of braille displays that support document types support epub. Leaning towards epub

James B – you can used epub in browser if you push hard enough

Willow F – folks from daisy know more about that

Manfred M – think what James said is right. Should find a way to make a reading system manufacturer to be able to do in next 1 or 2 years. Something that takes as little effort as possible to encourage widespread acceptance. Changing standards later, can we dealt with at that time and will happen regardless. 

Willow F – four kinds of tech to think about. Embossers which all work differently, terminal only braille displays would rely on browser (all displays are terminal displays), hybrid braille displays which are all very different have basic reader and functions some only txt and some more complicated, then notetakers which are best for support and have browser and reader and better specs. The multiline displays are some level of terminal only, hybrid, or notetaker. 

Doug S – what operating systems do they use? Off the shelf? 

Willow F – Linux and android are very popular. Android for notetaker. Linux for hybrid. 

Doug S - browser engines open source that support. Does not seem like a barrier. 

James B – some custom operating systems. 

Robert J – some older ones run Windows CE.

Willow F – don’t know if we need to worry about older devices that no longer receive updates

Doug S - make decision informed by manufacturers. In my experience we should ask them to make an informed decision. Want to not make a bottleneck for every other system. Inform them so they can make an informed decision in the long run. 

Willow F – reached out to different manufacturers and the feedback was generally positive. Personally, not as concerned. When we put out the first spec, it is not unchangeable at that point. When we put out the first spec, we will get even more feedback. 

Doug S - does the spec specify that it is malleable. People may not be familiar with that. Might be worth pointing out specific design decisions we think people may have issues with and ask for feedback.

Willow F – good idea to be proactive. Think it will help when we have exemplars. 

Avneesh S - first, when we say epub is better supported by braille displays. is it because of html is the parsers.

Willow F - good question.

Avneesh S second, think all are saying that the spec should be future proof and done in a way that current should be supported out of a box. Do more research on these? Principles: our specification that path of evolution available and done in a way to have support within six months to a year. 

Willow F - agrees with the idea of adopting those as guiding principles. The part that is scary is delaying this decision too much longer, because too many other decisions depend on these. 

George K – are there any braille display that currently support epub? Think HumanWare has easy reader. Are people mostly opening epub on computer and using as terminal?

Doug S - do we have documentation somewhere else than here of ground truth and implementation and support of current manufacturers?

Willow F - the only file type that has universal support is the basics, brf, txt. Comprehensive list is difficult to find all the braille displays and what file types they support. 

Matthew H - thinks that brf file should not be disregarded. Many documents in repositories support these file types. Want to not break collection of brf files. Could be a significant failure point for adoption of ebrf. 

Willow F - great point to not disregard how files are consumed today. Brf is great for casual reading, not for other situations. Like not great for classrooms. Principles were to consider less sophisticated devices, but not to be held back by them. Possible for companies to write converters for support.

George K - clear on epub to ebraille conversions. And ebraille to brf would be likely pretty straightforward

Matthew H – agrees that converter would not be difficult. The issue would be that users are not used to needing to convert. Then people may default with the most basic file. Want to avoid different filetypes with different companies

Willow F – yes want to avoid different file types with different companies.
 
James B – what are the main things that we want eBraille to do? The critical one is navigation. The metadata - what do we do with it? probably have to be custom. 

Willow F – Avneesh had mentioned an idea to get support

Christian E – best of both worlds 0 what would that be?

Willow F – currently no braille transcription software supports ebraille

James B – how many epub reading software use a browser control?

Avneesh S - most of them

James B – so we are looking at browsers anyways

Avneesh S – when we talk about future proofing. The biggest thing is the dot epub. Browser cannot open dot epub. Complex zip. Is the struggle with dot epub. If you uncompress it – automatic support of browsers. The requirement of reading system goes away. Unzip it, open navigation system in browser, doesn’t touch reading system at all. This approach can be useful for ebraille. 

George K – daisy does not have a packages form, all exploded. Exploded is unzipped.

James B - question becomes what is the performance hit of using compressed files versus the exploded?  With exploded file sets you can store far fewer books. What is the typically compression of an epub versus uncompressed? How much memory do these braille displays have?

Avneesh S - we are not restricting people to use packaging.

James B – do we need to work out advantages and disadvantages of compressed versus uncompressed? How much time does uncompressing take on the fly. 

Robert J – curious - Make a file with an epub extension with ebrf files. Download from bookshare. What is sighted teacher thinks is a book and starts opening it up. What about adding to end of file name ebrf or something so we know ebrf file versus ordinary epub file. 

James B – would not call it an epub file. Would suggest the need to define a new file extension as a standard. 

Willow F – in some cases the compressed versus uncompressed is huge, some minor. Will do more research on the file size and such and share on mailing list

Manfred M - distribution may be a topic. Would it be easier to distribute compressed or uncompressed. The navigation part of it is potentially a risk for full support. 

Willow F – Avneesh can you write up your idea and send to mailing list

Avneesh S – will do. 

Willow F – following up on discussions in email.  

# February 27, 2024

## Attendance:

Avneesh Singh, Caryn Navy, Charles LaPierre, Christian Egli, Dan Gardner, Edwin Wong, Francisco Martínez, James Bowden, Jen Goulden, Jennifer Dunnam, Jmegginson, John Ylioja, Ka Yat, Maharshi, Matt Garrish, Melanie Romer Noel, Nicole Gaines, Robert S. Jaquiss, Sara Larkin, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Willow Free

## Notes:

CSUN summit – no decisions being made here. Idea to see each other in person and to have discussions. 

CSS best practices – wanting feedback and will make public soon

Nested items and lists – can be different ways

Packaging format to discuss next meeting

### Tagging best practices document

The paragraph or p element

Directions – div versus span. 

James B - recommend a transcriber note be a span class. Any other html tags for paragraphs like block quote should be included. Display is also used in a mathematical context. Quote is more literary. Continuation paragraph is not a block paragraph with no blank lines.

Willow F - agree with the idea of adding block quote

Christian E - not familiar with BANA. Not sure what class values are to be. Not prefix things with BANA. Maybe something else is more universal than BANA. 

Willow F - the idea is we would have definition with each of the class values. Even if not familiar with terminology you can see what was intended and see how it applies to your region

Jennifer D – in BANA transcribers note that is embedded would make sense as a span. But for transcribers notes that are a paragraph would it also need a div

Willow F - braille transcription software will do it. just put it in like you normally would do. 

Jennifer D - wanted to make sure that it would be limited

James B – block quote is a 7 5, display is a 5 7. In the UK. 

Willow F – could do a p with a class of a block quote. This would be bad practice. Pre-element is meant to be a last resort. Already transcribers that already do not apply markup. They just apply margins and blank lines. The same thing can happen with the pre-element. Marking up a puzzle to get tit to read correctly. 

Christian E - thought meant for code snippets. 

Willow F - there too, not just puzzles

Christian E – if we have code snippets. Seems like a perfectly legitimate use.

Willow F – legitimate uses for it. afraid of someone wrapping a paragraph in it.  The point is to highlight something concerned about. 

James B - in favor of having 3. Puzzle a great example. Example in document is a snippet of music with specific formatting requirements. Spaces are not compressed. Automatic line wrapping is disabled. 

Willow F - that is a concern. Possible for software to catch that. 

Matt G - chime in that format cannot force accessibility. Like from epub discussions where the content accessibility guidelines come into play. Get into using correct semantic structure for content. Can be dealt with.  Push people to better markup practices. 

Willow F - makes sense. Limit to what we can do. Adage of accepting the things that we cannot change.
 
#### Tables

Willow F - Tables are very complicated in braille. Places where you need guide dots, spaces needed.  Intersection of different pieces of braille rules that need to work together. Also, other table types. HTML has very specific elements to handle tables. 

Christian E – a bit confusing. All the elements in html that are part of how you mark up a table. Then mention class values. Class value only apply to the table element? Similar issue to lists? Make it clear where you can apply the class elements. 

Matt G - comment on the line sizing table – common on mobile versus computer. 

Willow F - great point about making sure it is clear. Agree that there is a need. These values can only be applied to the table. Best way to segregate.
 
Christian E - this section is about tables. This section is about elements. Discussion in the lists. 

Willow F – in the discussion on GitHub. List everything we are going to care about. Ultimately still assuming that you will know which ones you are making a class element. Need a separate thing for things that cannot have a class.

James B - we should say what you can apply these classes to. 

Willow F - will be clear what looks funny on first edit. Can always rework it. 

James B - consistency thing

Christian E - might make sense to remove it. Then only have elements you can attach class values to. 

James B - disagree – part of the reason is useful to spell out the elements to spell out the element that would be supported is to make sure it is supported. No version number of html written in spec. probably not support some parts of html like video. 

Willow F - good point. Easier to say this is what we support. Then to list everything that we do not support. 

Matt G - one possibility is to sub section the tables. Not just one big section where you are dealing with all of it.

Willow F - the big thing is the purpose of class elements are clear, which elements these are applied to.

####  Transcriber Notes

Willow F - right now generic. Span or div, and a class value. Anyone have anything to add to that. Transcriber notes in the fact that they exist are universal. Other braille regions are going to care about boxes but might be in different ways. 

Christian E – we do use asides. Some special braille formatting rules. 

Willow F – great, make an issue for that. 

Jennifer G – does it make a difference if a country separates the content from the box, but no start or end lines. 

Willow F - they would do what they do. Might be more of an aside. The need for a definition for the reserved class values and definitions for the headings. 

John Y – working with epub accessibility. Where a div comes up. Box sounds like idea of starting and ending line. Dividers. Can you have a box or class values for a certain type? 

Willow F - box is a very specific class value at the moment. We could apply it to something else. Like an aside. And have that have a separate meaning to the CSS. 

Caryn N - displayed paragraph. In BANA start display and everything within that gets indented. Then the end display. Displayed material for everything within that. Like a box or an aside. 

Willow F - great discussion. A lot more clarity on things that need to be done is best practices tagging documents. 12th of March and 26th of March for the next meetings. Will get those invites out. 

# February 13, 2024

## Attendance:

Amanda Whelan, Anja Lehmann, Avneesh Singh, Charles LaPierre, Christian Egli, Dan Gardner, Edwin Wong, Francisco Martínez, George Kerscher, Hrishi, James Bowden, Jen Goulden, Jennifer Dunnam, John Ylioja, Ka Yat, Kathy Segers, Maharshi, Matthew Horspool, Melanie Romer Noel, Michael Ryan Hunsaker, Nicole Gaines, Richard Orme, Robert S. Jaquiss, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Thomas Simpson, Willow Free

## Notes

Willow F - Big question – any point in best practices for tagging reserving class names at all? Just recommendations? Leave to software developers?

James B - What is the purpose of defining class names for particular things? CSS control formatting and layout. I have one – will state later to not bias
Christian E – elements that are simply spans or dif, like a line number, would need class attribute to identify. 

James B - mine is quick navigation. If we decide we want to navigate to a blocked paragraph, then you must reserve the class name for a blocked paragraph. 

Willow F – my thinking of reserving specific class names – the user interface does not have to match what class names we use. What the reader sees can be called anything by the local software. Markup not seen by reader or creator. If we don’t reserve class names, then we are leaving a lot of work up to software developers. Might end up in a situation where braille files are fractures. We are already going to have to extend CSS. Taken off burden and ensures commonality

James B - think authors should be able to see the markup. Always edge cases where things do not work as you expect. Braille software already has templates. Just have to translate to ebraille. Braille displays depend on the CSS not the class names. Focus on templates and html

Willow F – the codes, like in Duxbury, do not have to change. 

James B - they would change. New would rely more on styles and classes. 

George K – no envision class attributes to be used for navigation. We already have navigation

Charles LP – having reserved class names is interoperability. The same file can be taken different places and countries, and it will confirm to the different style sheets to match the local formatting. You can have one class used in multiple different places. 

Christian E – reiterate for page number and line numbers – no html element for markup. Need to attach a class attribute to this span. 

Willow F – part of the problem is needing to facilitate communication between braille transcription and other software. Reserving class names makes it easier for transcriber software to support. The goal is to not have braille fractured where support is not universal. 

James B – how is there a danger that a file from a specific software can’t be opened by a specific thing. Braille rendering is always the CSS. 

Willow F – the big thing driving me is that braille blaster is about opening different file types. See strange things and is difficult to support. Class names will not eliminate problems, but can make easier.

Nicole G – to chime in on page numbers. To ensure where base line so that everyone doing a specific way. We want to make sure the page number Is available. Pagination is important for our students.

Richard O – reading systems toggling the display of certain things. To render items differently. Can be an interaction between a reading system and the CSS.

Willow F – good point. 

Robert J – supports reserved class names. 

Willow F - with the CSS style sheet – idea of limited number of types of formatting that you can do on the braille page. Reserved class names make the process easier. Should be able to switch between style sheets to have documents match the local formatting

James B - to summarize - defining objects with no special html tags, navigation on items, showing and hiding items, applying different style sheets, consistency of authoring. 

Willow F - best practices document – what types of braille are not reflected? 

Christian E - should we have the prefix to say a class name out of a set of class names.

Willow F - we can make it a ticket and discuss it in greater detail. 

James B – music and multi examples exist.

Willow F – wants to investigate math more. Lot of use cases we can ensure we address. Math needs more clarity.

Jen G – BANA updating graphing calculator guideline. Would examples from that be helpful.

Willow F – it can be. 

# January 23, 2024

## Attendance:

Avneesh Singh, Caryn Navy, Charles LaPierre, David Holladay, Doug Schepers, Edwin Wong, Francisco Martínez, James Bowden, Jen Goulden, Jennifer Dunnam, Jmegginson, John Ylioja, Ka, Maharshi, Melanie Romer Noel, Nicole, Richard Orme, Robert S. Jaquiss, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Willow Free

## Notes:

### Reviewing documents and notification of changes

Willow F – tagging document is the highest priority issue. Will start with metadata in meeting. Before we get into that – asks for people to review documents in meeting invite and make issues in GitHub. If not comfortable with GitHub – can email mailing list. The last option is to email Willow directly. This is least preferred because we want everyone to be aware of what is happening. 

James B – way to find out when the wiki document is changed? Notifications?

Willow F – can set yourself as a watcher of the project. Will send instructions to the mailing list. 

Avneesh S – changes will be a comment on the issue. Will alert watchers

### Metadata

Willow F – Nicole made a very helpful table. What to require versus what to make optional. The wiki is to make this into a simpler format. Broken down into where the data comes from. The idea is to agree on what we want to require. Then can make decisions on what schema to base metadata requirements on.

The first section is Dublin core – dc description for that. 

John Y – in the Dublin core description is a synopsis, or do we just use as complete or incomplete status. 

Willow F – was thinking complete or incomplete. 

Doug S – don’t see the point in using a metadata field for something that is not a description. Makes it hard to find anything, or to impose microformats. Why not mint a new field. Make a field called quota extend

Willow F – great point. We need to revisit that issue in GitHub. 

Doug S – I fear that we might be reusing existing fields rather than minting our own. Good to reuse or not to misuse. 

Avneesh S – great feedback. Let’s split it into 2 parts. Is this information metadata should convey? Can dc convey this? In this case we need metadata to convey this information. We may need to investigate how to display this

James B – surprising that DC title is not listed. Title is the most important thing we need. 

Willow F – probably an oversight on my part

James B – seem to recall something about using the html tag title. Looking at Daisy books, they seem to have both

Nicole – dc title

James B – dc metadata title

Nicole - if dc title is not showing up there. It should be. 

James B - should we have dc colon date?

Avneesh S - the title in html is the title of that specific file. The dc title if the title of the publication

James B - dc date is also important. Date of the original source, date of the original production. 

Willow F – possible that I left that off. Will review and update

Francisco M – metadata categorized as optional that I think should be required. Like subject. Does the publisher refer to the print or braille version? Date for print version or braille version? Think also should be there. 

Willow F – good point. The original idea was only to require what we absolutely must. We can revisit on adding things to the original

Avneesh S - we need to think about if the field would be used by majority of people, or if mandatory then people would put garbage in. keep in mind

James B - was going to say a very similar thing. Not every book will have all these fields. Like not every file will have an isbn. Do we need required, recommended, and optional. 

Willow F – good suggestion. Like the three categories

Nicole – important point about the isbn – rational to require a unique file set? 

Willow F - our goal is to make as perfect as possible

Robert J – are we presuming that we are always starting with a print document into braille? 

Willow F – has a minimum page size. 

Robert J – thinking of music scores, and things where the original format of the braille page is important

Willow F can set minimum page size to whatever is needed. 

Doug S – jumping back to the required optional thing. We may find that if something is optional people put in junk answers. Then if one thing is filled out then you must fill out associated fields. Think we want to capture that as a nested field. 

Willow F - interesting idea

Doug S - will see if can find any examples and make issue

Willow F – take subject – made a good point about subject being required. Individual places can require subjects. Wouldn’t be required for the file type itself. 

James B - how to check unique identifiers. GUID – globally unique identifiers. Way to make unique without the isbn.
 
Nicole - next question on how to get people to make

James B – get the authoring software to make them. Just need to generate once when you generate the book

Willow F - if we make it required, then any software would be required to include that feature

Franisco M – what is the purpose for metadata – just internal? Or a way to discover books? The focus will affect what is required

Willow F – really like the idea of a recommended section

Jen G - might be a concern that people would not be taking seriously as optional. Maybe name the name recommended instead of optional

Willow F – probably are safe to change title to recommended. If needed in the future can make an optional section

James B - metadata data useful for libraries, and the actual user. User can make meaningful lists instead of just file name strings are that meaningless

Francisco M - minimum required metadata make it easier to put into different catalogues

Charles LP – if we want ebraille file in bookshare then we need metadata. 

Willow F – we will take wiki and turn it into best practices document. The wiki is to help make discussion easier. 

### Required metadata

James B – suggests grade level is very confusing globally. Maybe use education level

Willow F - that is an easy change

Doug S - potential for confusion with education level. Is it the minimum education level or the appropriate level? 

James B – in the UK we have reading age. 

Jen G – reading level in Canada

Willow F - education audience? Can update in the wiki and make issues

Jen G - braille code in recommended versus required? Regions where a second language is prevalent?

James B - more than one braille code in a book? Like a dual language dictionary?

Willow F - maybe in the order of which one appears most, then list the others

Charles LP – would make the braille code required

Willow F – compelling reason. Including back translating

# January 9, 2024

## Attendance

Anja Lehmann, Avneesh Singh, Charles LaPierre, Christian Egli, Dan Gardner, Edwin Wong, Francisco Martínez, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jmegginson, John Yiloja, Maharshi, Matt Garrish, Nicole, Richard Orme, Robert S. Jaquiss, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Willow Free

## Notes

Next – January 23, February 13, in general the 2nd and 4th Tuesday of the month

### Reviewing process for making changes

Willow F – confusion is my fault. Proposing a system of editors and authors. Editors group small. Help prevent errors. Writing style more consistent. Authors will be basically anyone who makes tickets and proposed changes.  Tickets will be looked at by editors to implement changes. Authors need to know how to make an issue and how to comment on an issue. 

George K – If not familiar with html – the most important thing is to make your comment, and they can do the coding. 

### Idea behind doing a best practices document

Willow F – the thinking is that we don’t need to rewrite the html spec (i.e., p for paragraph). Take the things in html and give guidance on how those can best be used for braille. 

George K – want to use the semantics present in html

Matt G – best practices. We are not forcing people to do everything the same way. 

James B – do we somewhere to define the minimum html that is supported and any exclusions that are not supported.
 
Matt G – difference between best practices and specification document

Willow F – we will also have exemplars of this file type. 

Avneesh S – similar discussion in epub working group a decade ago. Support for html comes by default from the browser

George K – the epub systems today use the web browser to present information. Not writing code themselves

James B – some braille displays run on bare bones and don’t have a premade web browser

Willow F – future creative solution - software that converts the ebraile file into something they can understand.

https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#quoting-code 

### Use of the words reserved class values

Willow F – element, boxed text, div, reserved class values. Choice of the word reserved is helping guide the development and help inform on where to go, how to work with spec

Charles LP – one caveat – freedom to do whatever they want. Problem is file then goes somewhere else and they can’t override the reserved classes.

Matt G – reserved aspect is the class names that are defined by best practices. Can’t reuse names. 

James B – initially thought no reserved words, all braille programs use different names. We don’t need reserved class names. Helpful to know why we need or don’t need reserved class names. 

Willow F – the Bana template can stay the same with the names used. The user experience is not impacted by reserved names used. The reserved names happen in the background. 

Christian E – the ebraille format is also a distribution format. To exchange between different areas. Some of the things are just identified by class name. 

James B – don’t need reserved class names to go between countries. Need to work out a list of things to note. Thinking of navigation functions for the user. 

George K – if we have a paragraph and paragraphs are normally like “this” then we don’t need a class name for the default paragraph. Do we need a class name for the paragraphs that are different?

James B – yes

George K – so when we are taking a file from a publisher not in braille, we would get the default braille out. task is to apply the styles that are different in this case. 

Willow F – nimas accessible file type is great. It is also permissive and the files you get are great mostly. Occasionally get files where things were done a bit differently but still to the specification. What happens is that we now must decide – do we ignore the unusual thing or support it? What to do with the next unusual thing? For braille blasters they had to define what they would use and what they would ignore. 

James B – same issue with epub files. 

Willow F – initially needed to transform braille files. Make a robust file type and let reading systems do their thing

James B – disagrees. For transcribe note – if not reserved name, then can’t directly navigate to transcriber note.

John Y – value in exploring what elements are unique to braille. 

Avneesh S – want to highlight difference between html and ebraille. Html comes with its own CSS. For things like ebraille interoperability becomes very important. 

Robert J – on the reserved class names – any thought as to something like picture caption

Willow F – link in agenda takes to best practices document. It is rendered and doesn’t show all the code. For emphasis could have used a span – the problem with doing that is that screen readers may not recognize it. if you have emphasis and put a class on it. we don’t need a perfect spec for the mvp – but we should be thinking of these things as best as we can. 
 
# December 12, 2023

## Attendance:

Anja Lehmann, Avneesh Singh, Caryn Navy, Charles LaPierre, Christian Egli, David Holladay, Doug Schepers, Edwin Wong, Francisco Martínez, George Kerscher, James Bowden, Jen Goulden, Jennifer Dunnam, Jmegginson, John Ylioja, Joshua Miele, Ka, Maharshi, Matt Garrish, Michael Ryan Hunsaker, Nicole Gaines, O’Reilly Alice, Peter Brass, Robert S. Jaquiss, Sara Larkin, Sarah Welch, Steve Noble, Susan Osterhaus, Svetlana Vasilyeva, Willow Freeman

## Notes:

### Work going forward. 

We would like you to use these class values when applicable. How to propose changes? If you know how to use git hub – pull down changes, make edits yourself on separate branch, make pool request, edit team reviews, then it is approved or not. Not realistic way for most people.
 
Alternative method - copy text you want to change. Paste it into a ticket, put what you propose to be changed and why.

GitHub desktop – does a lot of the git hub stuff for you.

How straightforward the change can also change the complexity of using git hub.

Ticket and issue are different things.

Issue is about one thing you want to see changed. Once consensus, then editor makes changes and do pr, merge, then close issue.

Tagging best practices document.

Metadata document.

Can do issue for pull request.

Tracking changes - all changes need an issue.

Willow to make wiki to describe process.

Robert J - result is ebrf format is html document.

George K – all operating systems support html. Building reading system would take advantage of all the stuff that is built in

Willow F – exemplars of ebrf, and validator

Joshua M – likes wiki idea. In addition to tooling, talk about recommended workflow. Also cultural stuff about GitHub. Cli – recommended for screen reader users

Bash is the interface recommended for command line, it is universal, allows cut and paste.

To edit in GH wiki – send email to Avneesh, he will check permissions.

Maybe use markdown instead of html – Matt – says has seen it tried but not seen it successful.

Christian E – thought text only format would be easier to edit.

Charles LP – abandoned because of complete tables. Caused the switch back to html.

James B – one monolithic document or break it down?

Willow F – have a best practices document for tagging, one for CSS, and one for metadata, spine, open to suggestions.

Still questions for CSS group.

Willow F will get wiki going, layout process, and how to work with GitHub. 

Next meeting – second Tuesday of January, January 9, 2024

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

# 2022-12-13 eBraille Working Group Meeting Notes
13 December 2022

Present: Richard Orme, Avneesh Singh, Francisco J. Martínez Calvo, Ashley Nashleanas, Jennifer Dunnam, Susan Osterhaus, dan.gardner, William Freeman, Manfred Muchenberger, John Ylioja, Danielle Montour, Marty McKenzie, James Bowden, Steve Noble (Pearson) (Steve Noble), mischa and marlies at SBS, Orbit Research, Sara Larkin, Basile Mignonneau (Association Valentin Haüy), Ka, Jen Goulden, Robert
Matt Garrish, Svetlana Vasilyeva, George Kerscher He / Him# Missoula# Montana, Charles LaPierre - Benetech - San Jose CA, Michael Hingson, Matthew Horspool (UK Association of Accessible Formats), Mike Paciello, Bert, Jenna Gorlewicz, Tkáčik Michal, Jennifer Sutton

## Agenda
1. Housekeeping
  * Please remember to say your name before speaking.
  * Notes for all meetings and for the tactile graphics taskforce are available on GitHub.
2. Minimum Viable Product document
3. Granularity of Use Cases

Discussion of organizational representation
Richard: We have been approached by some of the braille standards groups, which want to discuss how this initiative might relate to their work. Five-part way of working together:
* Understand how this initiative will interact with braille-standards bodies/authorities. Examples are World Braille Council, BANA, International Council of English Braille, etc.
* Approach is to develop future braille and graphics file formats through consensus approach
* Recognize the contributions from braille standards bodies are warmly welcomed to participate. Those who wish to participate will need to complete the application form on the Daisy website. If we're officially informed that someone is from a braille standards body, we will recognize in the meeting notes that they are participating in an official representative capacity.
* On request, we will provide a written status report for the meetings and newsletters of these entities.
* On request, we will field someone to the meetings of braille standards bodies to discuss the initiative and answer questions.

Francisco is representing the Spanish Braille Commission.

James Bowden mentioned that many participants are wearing multiple hats and that the contributions of hardware and software developers are equally relevant to those from braille authorities. Will we indicate their representation?

Richard suggests we do that and put that info at the top of the meeting notes. 

William said he would like to keep a running list so Lara Kirwan and William can keep track of the info in the notes.

Matthew mentions we could include the organizational representations in a separate document on the website. He also mentions that we should ensure we reach out to braille organizations. Richard would like guidance on how to know who to invite; multiple people recommend asking Judy Dixon.

Jen talks about having more than one role. She indicates she is participating thanks to the support of the company she works for but that she is officially representing BANA, not her employer.

Richard asks why approach Judy. She is president of ICEB and has good relationships with English braille authorities, was involved with the World Braille Council (WBC), and has a "fantastic phonebook." (Kim, who has attended these meetings, is chairman of the WBC.

It is agreed to put the attendees and their organizations in a separate document.

## Minimum Viable Product (MVP) Document
### Making Change Suggestions
William: This document is on the GitHub. Its purpose is to determine the bare minimum for us to consider this document is complete—even if we add to it later. These helps us declare what our purpose/priorities are. He wrote a draft and then worked with people from DAISY and with Anja to refine it. Thanks to those who have already entered comments in the document. Does anyone want to add to or questions to ask about it?

### Language Changes
George mentions the need to include to include something about the mechanism for changing the language via, e.g., ePUBs or HTML documents. 

William: Says it makes sense and would be easy to include this something about language changes to the MVP. Right now, it includes only braille code changes and braille grade changes. There has been discussion about this topic on GitHub. William says he thinks how the creation software handles language changes would be the same mechanism as code and grade changes.

Matthew asks if we really need a language change. If we already have code changes, is language change necessary? The code change would already address the language change. William indicates he doesn't know enough about international braille NS; he asks if changing the code automatically changes the language or if there are instances where a language change would be needed. If not, it should still be possible to back-translate.

James from the UK is concerned about the emphasis on backtranslation, since this is a braille-first file format, and some codes cannot be backtranslated with 100% accuracy. George says that people complain about the automatic translations to braille being accurate, and he echoes James concerns.

James Bowden says it makes sense to have this kind of markup as "advisory."

Michael says they are having to deal with similar issues. Using their Slovak braille codes with another language, such as for names and streets, they either use their Slovak letters or if there is some longer text, they will switch to a different code.

Svetlana thinks that language changes are still important, as multi-language documents are used a lot. It's not complicated for them because it is legend-based languages. Sometimes it can get quite complex.

James Bowden says the braille file contains braille characters, no matter the print script, what advantage is there to mark the language change in the braille apart from backtranslation?

Manfred, who says he is not a braille expert, said that since we will be using Unicode the letters are less complicated. Still thinks that language is important, especially if the book has more than one language in it.

Matthew Horspool, still not convinced and thinks the code switches would handle that. From a user's perspective, it would facilitate automatic cataloging. E.g., if a person wants the book in SEB, they would know right away if the braille is in UEB.

William mentions that this info can come in metadata. James concurs and reminds the group that this is advisory.

George says that we have the lang attribute in every markup language, so it "comes for free" as an attribute for that word, sentence, or paragraph. Then its up to the reading system to do what is appropriate. He has settings on his machine to switch to a different language as needed. Other reading systems will be similar.

William asks about—for the MVP—the possibility of identifying language, code, and grade changes in markup but not require them. Have users/customers demand them if they need to, but not require this.

Manfried: RE the MVP in general and perhaps in this case specifically: Should we have a mechanism in place that does not prevent use cases from going further? So while we don't have to have the language in there, but we should not prevent our new standard from including it.

William clarifies that the group has not settled on whether we should allow these things but not require them, and he asks if it this could be something that a group could require locally. Does that over-complicate things?

Dan Gardner: This could be optional, not required; this is how he does project-planning.

Richard: The MVP as a document could include something about language markup but having it would not a requirement in produced documents.

Avneesh: Clarifies the purpose of the MVP is to pinpoint what this group should be working on. Later, we can discuss what will be mandatory features versus what will be optional feature. Do we want to invest time in creating the content for the 1) switching the braille codes or 2) switching the braille grade, and 3) switching the language? Language will be free, but we'll need to work on braille code and grade changes.

William: Thinks it would be useful to include braille code and grade changes. These will be useful in many parts of the world, even if not everyone uses them. Otherwise, backtranslation will be much harder for everyone. 

Dan asks if the MVP includes anything about providing the actual equivalent text so you don't have to rely on backtranslation.

William: Yes, there has been discussion about and there is a use case for things like text-to-speech (TTS) and interlined embossing.

Robert: Asks about whether somewhere in the spec this information is included in the file somewhere.

George points out that this is in the metadata. He then says that the more markup we allow (though not necessarily require), the better off we'll be in twenty years.

George says that whenever there is a transition in the braille, like going to Nemeth or Music or something, is there a standardized way to identify those transitions? William says that's true for UEB but not necessarily for other braille codes.

James concurs and says sometimes there are just layout differences that indicate braille code changes.

Richard reminds that we're discussing the MVP of the specification—not the file format that will be produced later, already in the MVP are braille code and grade change, and the group seems to be saying we should include language changes in the specification; further on we can decide whether these are required or optional in the files that are produced.

William names the categories currently in the MVP:
* navigation,
* semantic markup (SM), with list of different types of SM
* formatting,
* tactile graphics,
* metadata—long section on this and what kinds of metadata we're including, and
* encoding (indicates we are going to use Unicode UTF 8)

If you have questions, notice omissions, etc., you can put comments in the MVP or discuss them now, especially if it's something controversial.

### Type forms/Emphasis
James asks William to say more type forms and emphasis—Are they for showing/hiding text? Wouldn't we have to specify that as well as use indicators for these things? Why are we including them?

William says the purpose is primarily for backtranslation, doesn't think it will be necessary to include indictors for showing/hiding text. He gives examples from UEB where there's markup for type forms and emphasis, such as bold and script, and says it would be useful to have mark up for these even though there are indicators in the braille to represent them.

James mentions that there are different ways italics can be shown in different languages and that's a lot to expect from readers.

Matthew: Is in favor of hiding the indicators. Asks if James if he wants to hide the text between the indicators.

James: Not the text, just the markup. This is in one of the use cases.

Matthew: The indicators will be shown as braille dots, so do we need to say what the indicator is or can we just say this is bold or this is italic or this is general, etc.? He was curious because he was wondering about the possibility of hiding these indicators. What are the things that one might want to hide or note hide? Matthew says you'd have just a generic indicator type and then separately localize them for each braille code.

Robert doesn't think you'd need the indicators in braille when backtranslating the text, doesn't think you'd want the indicators in print.

James says that is not entirely true but the print is different typeface and it is deliberately ignored in braille. Example: In print, most headings are bold, but in braille the bold is ignored since centering the heading is sufficient.

William was thinking that the markup would only indicate when emphasis was used in braille and not worry about times when it was suppressed.

Robert talks about how odd it would be to include markup for something that is not included in braille.

Jennifer wonders if we want the styles to do some of that. If we can allow the styles to handle the backtranslation.

Matthew says he agrees. He says when he was a transcriber he would remove emphasis early in the transcription process. If he had to put this information into one of these new eBooks, he'd have to change his workflow substantially. He would not be in favor of including emphasis info that isn't currently in the braille already.

William says as a transcriber he wouldn't want this either. There aren't enough transcribers right now, and they already have a difficult job following all the rules. 

### Handling Further Discussion of the MVP
Manfred asks about what the preferred method is for discussing the MVP further.

William says you can edit directly, comment on the ticket, or email the mailing list. 

Avneesh prefers commenting on GitHub so that this one issue will be in the same thread. If it's difficult, then send an email.

George says that on GitHub if you sign up for notifications, you'll get an email when someone makes a comment; if you reply to that email it will be inserted as another comment in the issue.

William suggests that when you want to reply to the email you select the entire email message, delete that message, and then draft your reply. Otherwise, the original email will be included in the comment on GitHub—there will be a lot of unnecessary text, which may prove problematic visually and with a screen reader.

### How Software Reads Files/Formatting
Basile asks about use cases, mentions how on the DAISY reader, files read differently depending on which tables is used. Duxbury and LibLouis do not interpret the code the same way. Should we work on another table, or should we unify the existing tables RE these new codes (not the text—just the code)?

William asks how applicable this will be since this is a braille-first document and it will happen at document creation. Is this accurate? LibLouis doesn't do markup at all, right?

James asks if this is where the CSS comes in. The HTML markup behaves differently in, e.g., Duxbury and LibLouis. 

William doesn't think LibLouis addresses style or markup.

James: LibLouis uses Unified Tactile Document Markup Language (UTDML) for markup.

William says that this is happening at document creation, so we shouldn't run into this issue. James is wondering if this is a CSS issue. Basile clarifies that a non-breaking space will get interpreted differently by LibLouis and Duxbury.

William said we will address this issue with a validator and exemplars, which can be opened by reading software. Assuming you can open these files, work with them, and meet these requirements, then you can say your reading software supports this file type.

## Next Meetings
We will stick with our plan to meet the second Tuesday of every month, only discussing meeting dates when we there's an exception. We will keep two meetings on your calendar at all times. The next two meetings are:
* January 10, 2023, 10:00 a.m. ET
* February 14, 2023, 10:00 a.m. ET

## Use Case Granularity
See Avneesh's ticket about the MVP
### [Issue 42: Breaking Navigation Further](https://github.com/daisy/ebraille/issues/42)
Avneesh created an issue (#42) that makes one of the issues about the MVP more granular. Check that out on GitHub, and we can discuss that if there are questions.

### [Issue #11: Open Files Quickly](https://github.com/daisy/ebraille/issues/11)
William added an issue (#11) about opening files quickly. The overall purpose of the ticket is to discuss volume divisions, but "open files quickly" is a more granular use case of that subject. We can create separate tickets that go into more detail about different aspects/use cases that fall under the umbrella of volume divisions. More granular tickets could address having a spine; allowing reading systems to sort through the files, know how they're related, and know which to open; the need of the reading system to remember your last position. The group may think of others related to open files more quickly.

Jennifer Sutton asked if there's an example of the standard way to indicate dependencies.

William: Avneesh's ticket entitled Breaking Navigation Further talks about how navigation should be broken down in a more granular way. In this ticket, he refers to the ticket number that his ticket relates to with the keystrokes #41, and GitHub automatically made that keystroke combination a link to issue 41.

George said you can add a label too.

Avneesh: Asked William to add an issue about backtranslation.

If you have more granular topics of use cases already on GitHub, please add them. The point is to get into the implication of the topic. Try not to worry about doing this incorrectly. If something is done incorrectly, it can be corrected. Once some more granular tickets get posted, William will send the mailing list links to those issues.

# 2022-11-29 eBraille Working Group Meeting Notes

Present: Richard Orme, Michael Hunsaker, Tkáčik Michal, Tina Herzberg, William Freeman, Samuel Proulx, samuel desmecht, Susan Osterhaus, John Ylioja, Matthew Horspool, Jen Goulden, Mike Paciello, Danielle Montour, Anja Lehmann, Avneesh Singh, Jennifer Sutton, Jennifer Dunnam, bert, Steve Noble (Pearson), Matt Garrish (Matt), George Kerscher He / Him# Missoula# Montana, Nicole Gaines (Nicole), Ka, dan.gardner, Francisco J. Martínez Calvo, Svetlana Vasilyeva, Andrew Flatres, Kim Charlson, Caryn Navy (person behind the video in today’s meeting is named David), Leona Holloway, Manfred Muchenberger, Venkatesh Chari, Sara Larkin, Ron Miller, Basile Mignonneau (Association Valentin Haüy), Amanda Lannan (ala300), Basile Mignonneau (Association Valentin Haüy), Charles LaPierre - Benetech - San Jose CA, Basile Mignonneau (Association Valentin Haüy), Jenna Gorlewicz

Lara Kirwan, who was not present, will watch the recording and take notes from there.

## Tactile Graphics Task force
The eBraille group decided to form a tactile graphics (TG) task force that will meet separately, in addition to attending the eBraille meetings. They will select their own chair, manage their own schedule, and meet until they come up with a standard for working with TGs. William will be on that task force, and he asked who else would want to join the group. Volunteers: Venkatesh Chari, George Kerscher, Michael Hunsaker, Tina Herzberg, Ka from NNELS, Susan Osterhaus, Dan Gardner and Christian (either) from ViewPlus, Leona Holloway, Mike Paciello (or someone else from Pearson), Avneesh Singh, Michal Tkacik from Slovakia, Sara Larkin, Elita Group (Svetlana Vasilyeva), Andrew Flatres (HW). If anyone else wants to join the task force, they should send a message to main email group. If someone else from your company wants to join in your place, notify the group via email.

William doesn’t expect to find a perfect solution for eBraille to handle dynamic TGs, but the goal is to find a way for the file format to handle the TGs “gracefully” today and into the future.

## Braille Encoding
What kind of coding do we want to use for braille encoding? Unicode vs ASCII vs something else you currently use, or do we want to enable multiple coding?

### Input:
Francisco: Unicode because the group wants to be international. He wants to avoid the issues they’ve historically had with tables and different languages.

Michal: Unicode. Thinks one standard would be best rather than using multiple types of encoding.

John Ylioja: A con for Unicode is the size issue. 

William: Unicode is three times larger than ASCII, but the TGs will be our main issue when it comes to size, so the encoding shouldn't matter very much. How will Unicode handle on lower end devices?

David from Duxbury supports unambiguous ASCII with Unicode as a backup. Mentioned the situation where multiple print characters represent one braille character.

Manfred: strongly supports Unicode for sharing across multiple languages. Did tests four years ago, distributed in both ASCII and Unicode and there are some older braille displays that can't handle Unicode at all.

Jen Goulden would not argue against Unicode. How much more work is it to have ASCII as an option? William mentions that this isn't difficult.

Matt Garish, has three separate encodings—UTF-8 vs UTF-16 vs UTF-32. This has come up in ePUB discussions, where they really should have only used UTF-8. ASCII is a part of UTF-8 encoding.

Jennifer Sutton: Asked if historically we currently focus on ASCII. William: Yes, though there are other similar encodings that are used. Aside from size, what other pros of ASCII would there be?

David from Duxbury wants us to make sure the ASCII is unambiguous. An example, in Japan, there are 47 different Japanese characters that are closely fixed to a particular braille cell. There's 16 or so other cells in braille that aren’t not used, besides space. So when you read a manual for Japanese transcribers those show those 47 characters as the representative Japanese characters. Duxbury has a mode for display that uses these Japanese standards. If we are international, we would learn about many different ways of representing braille characters on computers around the world.

Jennifer Dunnam: Thinking about two things—1) find a simple way to convert existing BRF documents to Unicode so they can be used in this new file format, and 2) ensure the interface would allow users to easily search this file format (like they currently do with six-key interfaces) and that it would support Unicode. William talks about how this issue isn't difficult to address.

Converting from ASCII to Unicode is not difficult (it isn’t on BrailleBlaster [BB]). It also is not complicated when you view an ebraille editor on your braille display.

William mentions how Unicode could change how we share braille within our community for the better. Right now if you send braillle to someone and they don’t have your braille font installed, then they will see the ASCII not the braille. With Unicode, we wouldn’t have to worry about all the braille fonts.

Tina: Asked if BB, Duxbury, and Braille 2000 (B2000) support Unicode.
* William: BB does in Preview mode, and APH is currently adding the capability to the braille view.
* William: LibLouis displays Unicode. Plan to make ASCII optional.
* David: In Duxbury, you specify the coding yourself, and Unicode is one of the options. Duxbury will make sure they can read and write these files. And internally made a commitment to take fixed braille files and turn them into reflowable files and make the correct file in this new format.
* Dan: ViewPlus also supports Unicode in Tiger Software Suite.

George: ASCII is teeny, and 3X teeny is still very small. Doesn't think size will be an issue here.

William, Jen Goulden, and Jennifer Sutton: Do we lose anything if we go with Unicode only?

Matthew Horspool: does not support have multiple encodings. Now we're tied to those forever more. Transitioning to Unicode should be easy enough and we should mandate that Unicode is the encoding we will support. He suggested we write tools that will help people transition their old files over to Unicode.

Charles LaPierre: agrees 100% with Matthew. Thinks it would be a mistake to go backwards. UTF-8 is already a standard and ASCII is a subset of that. We're not losing anything by going with Unicode.

Dan G: Older devices can't read Unicode. Matthew: Older devices that can’t display Unicode wouldn't be able to open eBraille files anyway. Dan: He wants to capture this information as a “known known” so the group doesn’t have to revisit the subject later. We could have a converter for all devices, so they can “drop it back down” if they needed to.

William talks about how backwards compatibility and conversion tools would help us with older devices. APH is working on a converter. Indicates it sounds like the group wants to go with Unicode, and asked that if anyone objects to say so now.

Venkatesh: Supports using Unicode and thinks it is the right way to go. He wants to make sure the group doesn’t lose sight of the fact that size is a factor. While there are gobs of memory on modern computers, Orbit still has some low-end systems with limited memory. For those systems the file size is a factor. This is not just a matter of available storage space on SD cards. Remember that when you're searching files, for example, if something is three times as large, it will take three times longer to do that search.

Avneesh: If talking about eBraille, if it's an HTML XML based format. In memory model of ASCII vs Unicode is not so huge, because the objects are there, so parsing makes things a little different. Avneesh recommends settling with Unicode and then evaluate any hardware issues come up with Unicode.

William: Key is addressing backwards compatibility and offering file-converstion tools that can address the size issues. Doesn’t want hardware issues to be problematic when this file format comes out and garners wide support, e.g., doesn’t want people to have to buy something new to be able to use this file format.

The group decided to go forward with Unicode.

## Goals for the next month
The next phase is identifying the technical requirement and the content document. This requires diving deeper into the use cases and building the requirements that will be used for the spec, potentially making more granular use cases.

Avneesh: Agrees with William about putting together the content document. He recommends forming a meta data task force. Before we do those things, though, he believes we should define and go deeper into the use cases.

Richard: Important to set up a graphics task force. Decouple that work so it isn’t a dependency for getting through the ebraille discusion.

William: The tactile graphics task force will meet separately and go over what file type/s to support and recommend, how we’ll deal with them. Then they’ll bring their recommendations to the main group. In addition, plan is this meeting will occur once a month, and we’ll primarily do our work via the mailing list and GitHub.

George: Tactile graphics task force can meet whenever they decide? The main content group whenever they decide. Asked if the whole group would meet monthly. If the main group needs to discuss the content document or technical requirements, then they could meet more than that.

Avneesh: Main group will address content, metadata, and other things. Do we want a metadata task force in addition to the TG task force? Is once a month sufficient, given that they will have a lot to work on.

Andrew: Told William he’d like to be on the TG task force.

Go to once a month for eBraille

Matthew fine with once a month, then we can re-evaluate after the holidays.

Manfred; if we have very specific taks, would probably be more efficient to have smaller groups. Maybe a metadata task force.

Richard: likes monthly meetings. Over the next month, he would like the co-chairs to evaluate what the forward plan is, see if the group is proceeding at the correct pace, and then determine if a monthly meeting is a sufficient timeframe.

William, Anja, and DAISY leadership can clarify the plan, including milestones, and then get feedback from the group via email. Once milestones for progress are established, they can determine if monthly is a doable time frame. Anja: You can always email the group and use GitHub to keep things moving. Because everyone is so busy, this may be helpful, rather than trying to align all of the schedules, people can work on things when it’s convenient for them.

Michael and Jen: Agree with this plan.

At William’s request, Avneesh said he would help start the conversation about working on the content document. He referred to Matt and his having the mainstream standards.

William: How can the group contribute until when we meet next?

Matt and Avneesh found we are not at the right place for the use cases to make the content document.

Matt: Start constructing an idea for outlining the spec, which requires an understanding of the technical details of what needs to be included in the content document. This means they will have to go through the use cases again and determine the key requirements. Need to plan out the specifications doc and how it will line up with the use cases. What are the impediments to it being 

Avneesh: We have the technical document, and it would be good to prioritize for a minimal viable product (MVP) and then go back to the use cases and define them more so we can get into the detail of the technical requirements. Matt believes this will take the most work at this stage.

William volunteers to draft the MVP on a wiki and allow everyone to review it by adding comments and making changes. Then with that document in place, the group can go back to the use cases, making them more granular and provide info to flesh out the technical requirements.

Duxbury (David): recommends getting a category of the use case area in time for the next meeting, just to give everybody an idea of what information is needed to fill this out much faster.

Avneesh: Is everyone available after two weeks, it’s a possibility. Making decisions via a teleconference expedites things, but that means we need to make sure everyone is available.

William: Because of the upcoming holidays, he recommends meeting December 13, and then begin meeting in the middle of each month. They could provide a draft of the MVP, and go through a category of the use cases to give everyone an idea of what’s expected. He clarifies that it will not be perfect; it will be a starting point that people can create a better version.

Dan, Jennifer: like the plan because if we can take a category and those who are more experienced can model how we want to present more granular use cases as we're working on them together.

George: December 13 and January 10 meetings? Richard, Dan, William: yes to both. Make them the 2nd Tuesday unless that poses a problem for anyone.

Action Items
* William will make a draft MVP statement on GitHub
* William and Anja meet with DAISY before sharing with the group and go over the category of use cases to address.
* William will email the Tactile Graphics taskforce and start the conversation about its meeting schedule, tasks, etc. Do we need our own mailing list? DAISY has volunteered to make one if needed.
* Jennifer: Likes the idea of more experienced people can go through a category of use cases and model how to work on them for those with less experience. If they can demonstrate how you define more granular use cases, then she feels like she can work more independently. 
** Co-chairs and DAISY will meet to discuss which category of use cases to cover at the next meeting.

Next meeting is December 13th and then January 10th.

# 2022-10-18 eBraille Problem Statement Use Cases
Meeting Notes

Present: Avneesh Singh, Nicole Gaines, William Freeman, George Kerscher, Anya Lehmann, Matt Garrish, Jennifer Dunham, James Bowden, Charles LaPierre, Francisco J. Martinez Matthew Harspool, Dancing Dots, Jen Goulden, Jennifer Sutton, John Ylioja, Peter Sullivan, Ka Michael Hunsaker, Mike Paciello, Orbit Research, Peter Tucic, Rianne LaPaire, Svetlana Vasilyeva, Tkacik Michael, Bert, Lara Kirwan

## Use Cases
### 6- or 8-dot braille or both?

James will write this use case. What does the group think?

So far none of the use cases for the ebraille file format state which dot configuration we need. This affects how we encode the braille. ASCII is mainly for 6-dot braille, so 8-dot would be clunky. Do we want to focus on 6-dot, 8-dot, or both? 

Peter: If this is an international group, we should account for both since many countries use 8-dot.

Jennifer: both.

Francisco: Why not have both? What about Unicode, since there are codes for both 6 and 8?

James: Clarified that we aren’t discussing the encoding, rather we’re discussing whether it should be 6- or 8-dot or both. We need a meta thing saying it’s 6 or 8, because if it’s 6, you don’t want to have blank lines between rows of braille. 

William: Asked if anyone disagrees about using both 6- and 8-dot.

Dancing Dots (DD): Supports both because we need to... He doesn’t like 8-dot braille, and this technology could be a way to focus on 6-dot braille that would be smarter. Mentioned Louis braille experimented with a lot of dot configurations and concluded that 6-dot was the least ambiguous. Said 8-dot braille is “a fact of life” that we need to accommodate. Dislikes 8-dot and does not think it serves blind people well. Suggests this effort could be a way to focus on 6-dot braille that’s smarter.

James: Most literary codes are 6-dot. DD: Music code is too. 

### Tactile graphics
William: Concerned there isn’t a use case for tactile graphics.

George: Added one for having a hotspot label you could press to see what the graphic is. He also mentioned one related to the “tour” (aka, an audio description) that can be used in a diagram picture. There are at least two for tactile graphics; he submitted them right after the APH conference.

Peter S: Wants to see those use cases. He has two people he’d like to invite to these conversations. William welcomed that.

James: There are other issues involving graphics, but they aren’t marked as use cases. An example is the text description for graphics.

William: It’s marked as issue #24, content spec, high priority and use case. The deadline for adding use cases was last week, but should we keep the window open a little longer?

Jennifer: High level idea that may be covered by existing use cases, but she would like to add something about geometry and maps. They aren’t exactly what we’re looking for, but are these areas we should cover to see if people can think of use cases when considering geometry and maps.

Nicole: How will we indicate whether images are information-bearing versus “eye candy”? whether the image is “reworked” from being aimed at a visual learner to being displayed in a tactile format. Concerned that there will be an expectation that one could automatically generate this format from another source file format, and it would be immediately renderable without further info or the efforts of a skilled transcriber. Concerned about what it will look like if the groundwork is not laid to provide quality graphics. What workflows do we need to lay out? How will the graphics be generated?

Avneesh: Those are very good points. He’s concerned that graphics are a wide subject that needs a task force that focuses just on graphics, with the participation of the hardware manufacturers. With their help we can figure out device limitations, how the algorithms interpret the JPEG and PNG images, and whether they can be automated or not.

William: Per Nicole’s comment: He assumed we were talking about a prepared file. We need to point out now that there is the possibility that someone will create a “dirty” ebraille file that was machine-prepared where the graphics were just the images that were in the starting file (NIMAS XML, EPUB, etc.), and now the file isn’t that usable—and graphics in particular will have very little (if any) use. It may be worthwhile to have a use case about the quality of the TG and whether or not they’ve been prepared in a specific way.

Peter T: From HumanWare’s perspective, the TGs need to be prepared, and we would need something like a disclaimer to indicate that.

Charles L: We need a use case for maps. Maybe Mike May from Good Maps could provide one.

George: We will need metadata on TG, since some will be for 3D models for external printing or for displaying on of the newer dynamic tactile displays. For example, images in JPEG format will be terrible, so “you need to know what you’re getting.”

Peter S: It may be useful for the reader, depending on their available hardware, to render the TG and have available more than one version of an image to work with.

George: Asked Charles if it would be useful for the group to see all of the work they did at the diagram center with maps that could be produced? We didn’t have a dynamic tactile display—just 2D, 3D, tours, metadata associated with grade level. Said that work may need to be resurrected.

William: We will give people one more week to submit use cases about TGs and other areas, and William will send an announcement to the mailing list. Even if something is added that ends up being about the reading system and not the spec, it would still be useful for a TG task force to address.

Nicole: Avneesh, what do we need to have ready by the November DAISY board meeting? Are we on track to provide information at that meeting?

Avneesh: 90% of the technical analysis document will go to the board, but they are not technical experts. RE use cases: Said we’ve done a wonderful job with the use cases. At the same time, we need to cover the use cases more granularly. The board needs only a high-level view of what’s going on with this project, but this group needs to go into more technical detail.

Francisco: What’s the best way to send comments about the document itself (not the use cases)?

## Technical analysis document review
Avneesh: This document is on OneDrive, and we need to give the team editing rights to the document. This document doesn’t go into technical integrities, but rather a high level/strategic level view. Main objective of the document: provide high level direction, provide recommendations, define where we’re going. We have analyzed the use cases, pulled out the technical requirements for them, figured out which of the existing specs support these technical requirements (PEF, PDF, HTML, DAISY XTML, etc.). In conclusion we compared the various specs and which is the good way forward. For example, for packaging we identify the specs that are already there. We are not providing a recommendation at this time because when we get into more granular use cases, we’ll be able to figure out the best packaging format. We’re providing the direction that that are three options to choose from in the future. Similarly, we are not providing specific recommendations about graphics, only that we recommend creating a TG task force that works closely with hardware and software manufacturers.

James: Linear braille formats are one file type that aren’t mentioned in the technical document. He isn’t recommending them, just mentioning them in case we want to “close them off” if we don’t want to use them. BANA and Duxbury both, and a Danish one have linear formatting.

Peter from Duxbury: Theirs was intended to be based on the BANA format but he can pretty definitively say that no one uses it. 

Jennifer S: Asked James and Peter to explain what this is.

James: It is a halfway house based on the US ASCII computer code (a BANA standard), and it has markers in the text indicating this is a heading, a table, etc. It meets some but not all requirements for eBraille.

Peter: The markers are pure text. 

James: We should mention this format of braille and then indicate that we will not include it.

Jennifer: Would it help to go through the BANA specs and make sure we cover what that document covers? This is not necessary. 
Peter: No, it’s not the worth the effort to investigate. If linear braille is needed, it can be done on the fly.

Jennifer D: The linear braille specs are not maintained any longer, and other things cover the issues better now.

Avneesh: We will mention this and then close it.

William: What are thoughts about leveraging the recommendation related to HTML/XHML and CSS for this work and keep DAISY XML as a backup.

James: Concern with XML is that it’s verbose and memory intensive. A lot of braille displays don’t have a lot of memory and pre-processing power.

Peter (Duxbury): While Peter is correct, then cannot be the primary concern in that, of course, pre-processing of something for generation of a more specific format for a particular device is always possible on a PC.

James: Yes. Would like to compare the size ratio, for example, for a typical book in standard BRF format, as it currently is, in PEF format as it currently is, as an EPUB as it currently is, just as a size comparison.

William: Size and complexity need to be considered, and we have agreed we wouldn’t limit ourselves to only what a low powered device can handle. While NIMAX XML files have a lot of images and can get very, very large, not all the images would need to be reproduced; that throws off the size a bit. Will share some of the work in this area on the mailing list. Asked team to share other info if they have it.

Francisco: Said he tends to defend BRF because “we’ve” been very happy with it. The only problem with that format is that it’s underdeveloped. But it has potential. It’s XML and you can do with it the same thing with a DAISY book. It isn’t that these file types are not capable... they just need to be implemented. EPUC and DAISY are more developed than PEF. How long would it take to develop EPUB or PEF to become the standard we’re looking for? It’s hasty to discount PEF, because it isn’t developed yet. It’s hasty to discount HTML at this point.

James: Correct that PEF handles the internationalization issue, but it does not word-wrapping, document semantics, and it doesn’t handle graphics to his knowledge. That’s three out of four. Do you agree with that?

Francisco agrees, but says it has potential.

James: Reiterated that he isn’t advocating this, but DAISY, EPUB, and HTML already have document semantics, graphics, and word-wrapping. The only thing it doesn’t have is internationalization of braille. That’s why the document leans towards the XML-based systems.

Avneesh: Two options: Keep PEF as the base and put everything that DAISY and xHTML provide into PEF. Or we keep xHTML or DAISY XML as the base and put PEF qualities into DAISY and xHTML. In our analysis, we found that putting PEF qualities into these formats is much easier than putting all the qualities of these formats into PEF.

Francisco: He just doesn’t want to lose whatever we already have with PEF. I don’t mind if it’s PEF we go for or if it’s EPUB, but PEF has something. I’m not sure if that something is in those four options/big groups that were mentioned. If whatever we get has the functionality that PEF has today plus everything else, I’m happy with that.

William: That’s a good point. 

Jen: RE HTML having all these advantages but that it’s challenging to make updates because: Do the benefits of HTML outweigh the challenges?

William: The document lays out those challenges, but it may not go into specifics.

Avneesh: Extending HTML so the browsers get all of these capabilities is a huge challenge. Includes Mozilla, Microsoft, Google, etc. players. The workaround is the same as what we did in the EPUB world: We added extensions to Access HTML and CSS, so if you open those files in the browser, they will render them properly. The browsers know what is “garbage” and won’t use that. But braille displays, know and will use the attributes.

Bert: We cannot enhance PEF to include everything, but do we need to choose between HTML and PEF and CSS, or can we bundle them in the same file in a zip package?

George: Concerned about the architecture. Having all of the capabilities we want may be impossible to implement. While it’s necessary to be able to add TGs to PEF, we are going to have files that are focused on embossers that have different capabilities. 

Peter S: George, we need to be careful to stipulate there are two different kinds of implementations. One is to produce and the other is to render. Asked if George was specifically asking about producing.

George: I’m afraid of a reading system that will need to be built that will use the features, but production/the authoring side of things is a big issue too.

Peter S: If you’re talking about having different versions of the file formats or devices with different capabilities, it’s very important to include metadata that will help users to find the different versions of the files. 

Avneesh: Bert is the principal engineer of the DAISY pipeline project, and he is the person who is starting the transform of PEF and digital XML.

William: Should we post the technical analysis document on GitHub and edit it? If you aren’t comfortable using GitHub, you can ask questions via the mailing list.

Michael H: thinks having it on GitHub is a good idea, especially since it's version controlled. It helps us see the thought processes that happen as we come to a consensus.

Avneesh: Would it be better to put it on a wiki page instead, with markdown? The team decided that the wiki would be the better place to house this document.

James asked if we need to state that we won’t cover markdown. Avneesh said there are many challenges with markdown.

Dancing Dots: Please explain the difference between points 1 and 8: the reflow of information and the dynamic spatial arrangement of things.

James: Explained each of these items. Reflow is about ordinary text/an ordinary paragraph. If you create it for a 40-cell braille display, you want to still be able to read it on a 32-cell braille display. Line breaks will be in different places, but you don’t want “long line short line syndrome,” where one line is long, the next has 3 characters, and then you have to pan again. #8 is about how to display tables specifically. He wrote in a comment that there are many ways to display a table, not just in tabular form or what in the UK they call paragraph form (linear form in the US?).

William: It’s also things like vertically arranged math problems, e.g., nine math problems with three per row, and you need enough markup that you can reproduce in a way that makes sense on a line length that’s not necessarily the same as the line length the material was prepared for.

James: That has direct application to bar-over-bar music, where you have variable sized “chunks,” e.g., rectangles, which you need to rearrange if you don’t have enough line space.

William: That sounds like it’d be specifically interesting to Dancing Dots.

Avneesh: Is there anything else, in principle, that we need to address in the technical document (not just the wording)? Is there anything problematic that would mean we should not move ahead?

Charles: XHTML is the format we used in the EPUB specification that we kind of regretted, wants to make sure we don’t go down the same rabbit hole.

Avneesh: That’s a decision we will make later. HTML/XHMTL—We want to avoid getting into that, because last time that discussion took a year and a half last time. He will indicate that HTML or XHTML is something that will be decided later. He will post it to the wiki page tomorrow.

William: will post an analysis of the different file sizes and how they change from BRF to PEF. There isn’t a lot of room to compare NIMAS XML to EPUB, but we can at least compare NIMAS XML to PEF and BRF, and so on. If others have analyses, they would like to share, please send it to the list.

Two weeks from now is the DAISY board meeting, so we won’t meet for another month and do most of the work through GitHub and the mailing list.

# 2022-10-04 eBraille Problem Statement Use Cases

Present: Thomas Kahlisch, Avneesh Singh, Nicole Gaines, William Freeman, George Kerscher, Scott LaBarre, Tamara Rorie, Anja Lehmann, Matt Garrish, Jennifer Dunham, James Bowden, Charles LaPierre, Alice O’Reilly, Francisco J. Martinez Calvo, Manfred Muchenberger, Richard Orme, Matthew Horspool

## Agenda
1. Housekeeping
> Reminder about recording and notetaking policy
> Reminder to introduce yourself briefly when speaking
2. Finalize use cases and priorities—Main topic here will be to ask if there are any objections to the priorities currently in the GitHub project. Then we will discuss the following topics:
> Number of files to be bundled (just the braille volumes, or do we need to include a TTS file and potentially other versions of the same file)
> Metadata—what do we need to include here? Is everything adequately represented in [ticket #27](https://github.com/daisy/ebraille/issues/27)?
> Semantic markup—what do we need to include here? Is everything adequately represented in [ticket #28](https://github.com/daisy/ebraille/issues/28)?
3. Open for discussion of topics from members
4. Discussion of next steps

##Finalize Use Cases and Priorities on GitHub
### Priorities
Avneesh defined priorities
High required for spec to be successful
Medium may want to include in future revision and may be able to add them in the first version
Low out of scope

James emailed William and Matthew about use cases. William will bring them up in the course of this meeting.

### Current tickets to discuss
Manfred: Would like TTS to be a high-priority use case, rather than medium or low. William: It’s currently medium.

Three use cases to discuss:
* Will there be a TTS file? Other versions of the file, such as uncontracted?
* Metadata [ticket #27](https://github.com/daisy/ebraille/issues/27)
* Semantic markup [ticket #28](https://github.com/daisy/ebraille/issues/28)

### Relevance of TTS to Germany
It’s not relevant in every language but is def relevant in German contracted and uncontracted. Important for user to be able to switch between listening to it and reading it on the braille display. For example, start the book, listen to it via built-in TTS, and then switch to reading it on the braille display. We want error-free contracted braille. To make that happen, we’ll need the file of the original text and the contracted braille ASCII files. His group plans to package the braille edition of ePUB, text from commercial ebook and an ePUB to switch between the two. We were not planning to put in preprocessed TTS audio—just the TXT file that can be read by a TTS. Manfred indicated that this is important for the user and for the Library for the Blind, so it would be convenient to be able distribute this in one package.

### Discussion
William: Can this be left up to the reading system? Can the reading system back-translate the braille in German? Manfred: It’s not possible.

Anja: There are notetakers that can back-translate, but the results are not really good. She uses the notetaker and has the notetaker translate into contracted braille.

Richard: current usage of digital text in ePUB or Word file, where users have the TTS, e.g., and an on-the-fly translator to read the braille. Agrees with Manfred’s comment about linking use of TTS with different contractions. In this new standard, we want to include all of this in one file. The subject of the debate is whether or not to include in the first version of this new standard/approach the ability to use multiple versions in one file. Scope question: can we go straight to supporting multiple versions in the first version, or is this a solid use case? Does the format support it (not just a reading-system issue)? Do the authoring systems support it?

Manfred: While this is complicated, but if we don’t describe the mechanism in the standards, it would be harder to do this later. Avneesh agrees.

Francisco: How difficult will this be to do in the future? Will it be easier to do from the start? Consider instances where you have multi-volume works that need several files int he same package. Thinks this is a high priority.

Avneesh: 1) What Francisco is asking for is different from what Manfred is. If you have multiple volumes, the reading of the files will go first to second to third and fourth. This is marked as high priority. 2) Manfred is asking for two parallel tracts of files, essentially packaging two applications into one. For usability it is very important. It is marked medium because we want to consider in the design, but Avneesh is concerned whether it will be possible to do this within one to one and one-half years. The reason is that multiple rendition specification is nearly dead. It is too complex. There are technical issues that need to be resolved before an agreement can be reached. There’s an issue of synchronizing different files. Multiple rendition uses Manfred’s approach, but the publishing industry has not picked up CFI software. We have to verify if this is the right approach or if we need to look mapping IDs. This needs to be part of the design consideration, but it should not be part of version 1.

Manfred: It’s true commercial publishers won’t need this—they distribute braille files, but is that who we’re expecting to use this?

Avneesh: Multiple file specifications are not technically mature. It may work with CFI, but we don’t know if will work with all languages. These are the issues that need to be resolved before we can move forward, and it is not feasible to address them within the year-and-one-half timeline.

Robert: Has a braille display and uses JAWS simultaneously. If we include the braille translator in the device, you could create an ePUB file while the device synchronizes. Would like to control the braille grade and mentions a use case about technical documents that could be hard to read in, for example, contracted UEB.

Matthew: 1) Need to distinguish this from packaging multiple versions of braille in the same package. When talking about multiple braille versions, he wasn’t referring to their being in the same package. 2) Per Robert’s point and to ask Manfred: What are the situations in which forward-translation is not sufficient? What would the use case of needing this in an ebraille file and not an ePUB file?

Manfred: We already distribute ePUB files. You can read them on a braille display, but in the case of contracted German braille, there are a lot of faults with them. The quality is not good. Is our main use case to print braille or just braille displays and if just braille displays, is it worth it to have a new file format just for that?

Ka Li: This being medium priority makes sense. For those who want to learn different languages TTS with contracted braille, have it synchronized, and to include multiple files of text and good quality transcribed braille is important. 

William: There are a lot of good points for why to use the TTS file. Is it okay to keep it as medium priority with the caveat that we will include it in our discussion of the first draft of the specification. As we consider what we want to model this off of, what already exists, we would consider the addition of the TTS file and the synchronization ni the first spec. We don’t want to cut ourselves off from this option in a future revision.

Avneesh: Can we consider doing this in the first version, but if we aren’t successful will it be okay? Concerned about technical details. Strategically, if we design ebraille we should design it the way Manfred wants to package the ebraille files in ePUB or another specification, he should be able to do it.

Manfred: If SPS is the only organization that wants this, we don’t want to stop the group from doing something, but it is fine if we can put this under consideration.

Avneesh: We seem to be agreed that we will make it part of the design. When it becomes part of the specifications depends on the workload and when we can achieve it in the timeline.

Orbit Research: Supports having this capability as part of the design, although he understands it probably cannot be part of the first version.

William: It’s still medium priority, but we will def make sure it’s part of the design from the start even if it isn’t implemented in the first version.

### Metadata
William: James Bowden submitted this idea. He isn’t trying to make an exhaustive list. The reason for this ticket and the markup ticket is that there were several tickets were covering different aspects of metadata. This is meant as one ticket that covers why metadata is important and how to include it and what to include.

His is one ticket that covers title, author, publisher, publish date, ISBN. It references several tickets: page layout information (characters per line, lines per page), braille grades, braille code, and producer name. Does anyone have anything else that want to add to this ticket? William will add it to the ticket as something that was discussed in today’s meeting.

Robert: There needs to be a ticket for tactile diagram that says what system it runs on. A tactile diagram that can print on a View Plus Technologies printer or an index printer is a different file format, as opposed to a 3D diagram you can print on capsule paper. There should be a tag in there that indicates those images. William added knowing the medium and hardware requirements to the ticket.

Francisco: Made a comment with a link to NLS. The metadata they use is divided into two: core metadata (8 elements) and the extended metadata elements (many are important but including them may be too much for one ticket). He recommends including the 8 core elements (or at least a few of them). While he thinks the extended metadata is important, there might not be time to include it at this phase.

Avneesh: He summarized the group’s desire to make metadata a high priority and that we should move metadata forward. Suggests that the details be addressed in a smaller group.

Charles: Agrees to set up a task force to discuss metadata. Two additional points: 1) include accessibility metadata (how to handle tactiles in this package). 2) Bookshare specifically also requires copyright date, copyright holder, and a synopsis.

Group agrees that metadata is a high priority and we will need a group in the next phase to what the actual metadata requirements will be.

Matthew: Include metadata about the file or about the book? He wants to discuss this at some point, not necessarily now. William added this question to the note. He also added that a taskforce will formed to discuss this subject at the next phase.

### Semantic markup
This is marked as high priority. It is referenced somewhat in the problem statement. This ticket is meant to cover several use cases. The use case was more about the reading system, but it’s definitely considerations we want to make sure are included in the file standard. If we include semantic markup, there are navigation possibilities to consider. There was a lot of discussion in the ticket about how to show and hide elements and if you want the ability to back-translate at all. Also included were how braille code changes should be handled. If you don’t mark those up, how can you back-translate? We need to identify when a change would take place. We won’t discuss everything that needs to be included in the list, but are there are questions about anything in the ticket?

Jennifer made two points: 1) It doesn’t seem like a semantic-markup issue, but rather an issue of showing/hiding and the potential suppression of extra blank lines. It seems like a reading-system issue. Potentially notetakers or braille displays with screen readers can manage this? Is additional lines out of scope? 

William: Braille displays using current braille file types do suppress blank lines. With ebraille, where do those blank lines come from? If we’re using markup and separating from its presentation, suppression of blank lines should be easier since reading systems will be supplying the blank lines.

Jennifer: The semantic idea of marking up every single line so it can have a tag to “hang its hat on” to figure out what to suppress doesn’t make sense. Not sure if this is a semantic issue at all.

Avneesh suggested Jennifer add this as a separate issue on GitHub.

Matthew: The more markup we add to the file, the less like a traditional BRF file it looks and the harder it will be to reflect what the transcriber actually wants. Transcribers may add blank lines as part of typical braille formatting. 

William: BrailleBlaster uses markup in the creation of files (Duxbury may too). Even though transcribers have the possibility of using markup, a lot of them simply hard-code things using generic styles. Do you we leave the option to hard-code things? Do we have them rely on generic styles, even though it limits navigation possibilities. If we don’t include it, that limits the possibility that transcribers will use this file type.

Charles: With semantic markup where you can have preformatted text and add in the spaces and have tags around it so when a braille transcriber wants those spaces, they can put it in there and it will be tagged as such. Also, the tagging of code could solve the issue of regular text versus code. You could put on a different braille translation or not translate in the semantic markup as well. Having it in there could solve both types of issues.

William is adding all of this info to the ticket, preceded by “at the meeting.”

Avneesh: There may be special semantic-markup issues for braille. If we can identify what specific markup that is required for the braille but is not part of the DTBook XML or the HTML specification, it can be highlighted. It will things clearer, whether we can reuse xHTML or DTBook.

Manfred: We produce braille from an XML source and use some specific braille markup... that we don’t use in large print. There are several texts that are only used for braille, e.g., capital letters. Not sure if this is production-related or something we can figure out in the file form.

Avneesh asked him to send him information about that. In a conversation with William a year ago, he said there are two types of paragraphs: block and simple. In the DAISY XML and HTML, we have only one kind of paragraph. If there are other differences—something we need in braille—we should have a list of these things.

Matthew: He doesn’t disagree. He doesn’t know if DT Book has it. HTML has the notion of classes and CSS. Would it be possible to use HTML with a special type of CSS that allows us to add those extras in? It’s a special type of paragraph but it’s still a paragraph.

Avneesh: If we have a list, we can see if CSS can achieve it or not.

William added this to the ticket and will review previous drafts to see if something else can be added to this ticket. He asked others to add their comments as well.

## Next Phase
Deadline to finalize use cases is October 11. Make sure you create any issues or add your comments to issues already in there by October 11.

Richard: Suggested that when we meet October 18, we can review use cases and see what is emerging in terms of technical requirements.

At the October 18 meeting, a future meeting schedule will be discussed.

### Comments:
If you have further comments about any of this, post them on GitHub or send them to the mailing list.

# 2022-9-20 DAISY eBraille Meeting

In Attendance: Richard Orme, George Kerscher, William Freeman, Avneesh Singh, Matthew Horspool, Jennifer Sutton, Andrew Flatres, Anja Lehmann, Basile Mignonneau, Bert, Charles LaPierre, James Bowden, Jen Goulden, Jennifer Dunnam, Michael Ryan Hunsaker, Peter Tucic, Sarah Bradley, Svetlana Vasilyeva, Tkacik Michal, Venkatesh Chari, Lydia Smith

## Introduction

Meetings are being recorded for the purpose of notetaking and will be deleted after notes are completed. Anja asked if anyone objected to this; no objections.

Since these meetings are very short, the expectation is that you will come prepared to participate. All are welcome to invite others. As much discussion as possible will take place on github and through the newsletter so meetings can be used to make decisions and reach consensus. Please let William know if he has forgotten someone or feel free to invite people yourself.

Question: Are we using this meeting just to assign priority? Richard agreed, and Avneesh clarified that for unclear use cases or use cases pointing toward content and reading systems or authoring, the cases ought to be split into two.

## Issue 5 – Production of braille files 

Labeled as an authoring issue pertaining to how easily file is created. William stated the goal is for conversion to be as easy as File>Save As eBRF in braille production software. Tags will not have to be entered manually. James Bowden said that production tools like braille translation software should adopt this new standard.

Avneesh suggested that this is more of an implementation issue, not content specifications. He suggested issue 5 be skipped and returned to once work has begun on specifications.

## Issue 6 – Braille without any transcription errors 

Richard explained this refers to a braille-first file format. The encoding of the file needs to be consistent such that everyone uses Unicode or ASCII, etc. Michael looked at the original post from 27 days ago, positing having a digital text with pre-transcribed braille in Unicode rather than ASCII. That part was deleted.

Question: If it must be Unicode, what priority? James suggested high priority. It should be a braille-first file format

George asked if encoding was pre-transcribed for files to be converted. James said yes, the file contains characters directly read as braille characters. All agreed to assign this use case high priority.

Question: Do we close this use case now that we commit to Unicode?

There is another issue (3 or 4) about internationalization. William pointed out that Unicode files are 3X as large as ASCII files for the same content. He suggested we not commit to Unicode but commit to “Unicode or ASCII.” William updated issue 6 to include more detail. Avneesh and George said this issue should be revisited once architectural design comes into effect.

## Issue 7 – Synchronized switching between braille display and TTS audio 
This is also an implementation issue, outside of specifications. William says they could make the spec using Unicode and still do TTS audio. This would shift burden to screen reader developers.

Avneesh explained that his understanding was that there would be two files (braille first and HTML) and a mechanism to switch between them. He asked if this was achievable and if this needed to be packaged in the first version of specifications (as opposed to revisiting in the future).

James brought up use case 18 (having contracted and uncontracted braille in same file). Some countries have more than two braille coding standards. There could be all kinds of graduated braille codes for a learning scheme. If you have multiple files of the same text, you could have a speech file of that text. Not the same as back-translation. Multilingual files would be an issue, as well.

Jennifer proposed that TTS synchronization should be a medium priority issue. James, Richard, and others agreed. 

James pointed out that if you add a whole parallel speech stream, you will double file size. William agreed and mentioned that it will not compare to file size of tactile graphics, just something mentioned when we talked about using Unicode.

## Issue 8 – Reformat tables from spatial to linear as needed

William suggested that this was a problem for the reading software. There needs to be enough info in the file to be able to reformat from spatial to linear; tools in HTML and xHTML can be used to create a table so that we will know the contents of each cell and can reflow as needed.

Michael mentioned that use case 23 also has this as an issue and said this seemed to be a matter of implementation. All agreed to assign high priority.

## Issue 9 – Internal navigation via hyperlink

Question: Should we leave this to the reading system to remember where you were? Or should the author have to put in a link to the footnote and then a link back?

George clarified this was marked as a reading system requirement.

William asked what priority would having internal navigation links be? All agreed to assign high priority.

## Issue 10 – Hide text based on user’s preferences
This use case pertains to things that only exist in print because of the medium’s physicality (like running heads or page numbers); in BANA, page numbers take up 6 or 7 cells. A lot of space can be saved by hiding elements. This is more a reading system issue rather than implementation.

James mentioned there are several similar use cases and suggested changing the title to “Hiding header/footers and page numbers.” 

Question: Are we saying that semantics of a particular element would be the criterium for hiding or showing? Richard responded, “If we classify this as reading system, we’ve lost it. But there may be bearing on content specification.” James agreed there would be bearing on the file format. These elements need to be labeled for the reading system.

Basile asked if there needs to be a ticket about external navigation. William pointed out that whatever system we end up basing this on, we’ll have the means to travel to an external link. This needs to be a separate issue so we can prioritize and discuss.

Question: Would hiding headers, footers, and page numbers be high or medium priority? Charles replied that adding the semantics is a high priority to get into specification at the base level; we can figure out what to do with the reading system, but getting this functional with correct semantics will be much easier to do at the beginning than later. High priority to add semantics.

Avneesh asked that the title of this use case be changed to reflect what we have discussed.

## Issue 11 – Open files quickly

The goal in creating our file type is that files are not so large that they open slowly. One way to do this is separating braille into separate volumes to make them easier to open. 

George recalled a single braille file containing 1500 pages and being very difficult to open. It is part of the design of the file format to allow it to be broken up into whatever logical divisions we’re thinking of (like chapters). Avneesh clarified that if we have separate files, we need mechanism to read chapters in order.

All agreed to assign high priority.

## Issue 12 – Automatic conversion from excellent source files to E-Braille

We want automatic conversion to be possible. George explained that it is an important design decision to pull from the largest arena of source files that could be automatically converted. This will give us the biggest collection of content very quickly; if we can convert EPUB 3 automatically, we will have millions of files available

James said that this is an implementation issue, not to do with the specs. He asked if this has more to do with translation software and what formats they can handle. George explained that it is an issue of semantics being translated. Avneesh added that we need to ensure we have compatible structure markup that maps with HTML markup. There needs to be harmonization. Everything else is related to conversion and production.

Matthew said he would check for an exisiting use case on this issue and create one if it did not exist. He also brought up that too many semantics in the new file format could prohibit conversion.

Basile asked, “Have you tried new system that converts EPUB to braille? This could be a good way to check if semantics would be compatible.” William explained that in his experience with BrailleBlaster, the print file types (EPUB and HTML) aren’t specific enough to do a perfect conversion, but there is enough mark up to make a good conversion. 

Question: Do we give this a label of authoring as this is mostly about implementation or is it part of the content spec and we need to give it a priority? James impressed that we need to consider a minimal set of semantic elements we want to include in ebraille spec. Nicole agrees. This is an implementation issue. We need to be thinking about tagging and semantics from the ground up. From NIMAS standpoint, in K-12, we would want to ensure we can convert “straight out of the box.” There is a lot of content in NIMAS format.

William proposed labeling as an authoring issue and giving it a high priority. All agreed.

## Issue 13 – Dynamic refreshable tactile graphics for use in digital source files

A tactile file format would be useful not only in this specification but wherever you want to have a refreshable tactile display. George said he thought this would be an independent spec unless we can find an existing standardized file format.

Question: Could SVG be used here with certain additional requirements? What additional requirements do we need in a tactile graphics format? 

George detailed an instance of him creating an XML vocabulary to describe graphics. James pointed out that information could be included as metadata in an IMG tag. A JPG could be used.

Question: Do we use regular image formats and then rendering becomes a reading system thing? James replied we could use a regular file format, define it dot by dot, or many more ways.

William asked, “How much are we willing to burden the reading system when it comes to graphics?” If it is now the reading system’s job to OCR to print then translate into braille, that could be quite a burden and limit support for file type (among embossers especially). Matthew added that we need to preserve tactile graphics rather than render print ones.

Question: What’s the minimum viable graphic we need to include pre-transcribed graphics? The ability to render other image formats should be medium priority. For Richard, the minimum viable is tactile graphics created by an expert. For James, minimum viable would be monochrome, pixel by pixel, would not be scalable. Richard suggested that first stage designed in such a way that it has future extensibility.

Andrew explained that with PDFs, we can create meaningful graphics and braille symbols to multiline device (either OCR device or OCR the pdf or capture if written in a text environment).

Venkatesh proposed from his experience that popular graphic file formats should be supported as an embedded file or a link, and then we would leave the parsing of file format to the reading system. We would not limit the types of files that could be linked or embedded. Things like labels could be added in braille, either as metadata in graphic file or within ebraille file (leaving to reading system to connect metadata to graphic image display). We should not limit more capable readers.

William asked that this be its own use case (do not limit file type, explain how content spec handles images, then leave it up to reading system to create the graphic).

Question: If a single-line braille display cannot represent a TG, what is the fallback? Take the description from the alt text.

William proposed authoring and content spec and high priority. He also added a reading system tag. Avneesh asked that we split this use case into several separate issues. Richard asked that we revisit this at the beginning of next meeting. Basile will file this as an issue.

## Conclusion

Question: Would there be any objection to having Anja, William, and DAISY personnel assigning priority to the remaining issues with the provision that their decisions will be discussed through github and at the next meeting? 

All agreed. These priorities will just be a suggestion, all can comment.

# 2022-08-23 eBraille Problem Statement Use Cases

Present: Thomas Kahlisch, Avneesh Singh, Nicole Gaines, William Freeman, George Kerscher, Scott LaBarre, Tamara Rorie, Anya Lehmann, Matt Garrish, Jennifer Dunham, James Bowden, Charles LaPierre, Alice O’Reilly, Francisco J. Martinez Calvo, Manfred Muchenberger, Richard Orme

## Project page, mailing list
Richard published an updated version of the problem statement. Charles recommended some changes, and he also made some punctuation changes. Next level is to create a Project page with info about the project, a mailing list, and the problem statement (including an HTML of the problem statement and a link to the GitHub). The problem statement is on GitHub. We can continue to tweak it in the coming weeks via the issue tracker. Suggestions from Manfred will be addressed in the next few weeks or so.

Meetings: who should join and how can we moderate the attendees list?

Avneesh has created two directories for the problem statement in the GitHub; one is final and one is a draft directory where further iterations of the problem statement can go on. He created a directory for use cases, where the use cases can be posted.

Avneesh said he included a Drafts folder for managing use cases for now, rather than using GitHub’s branching method, because not everyone on the committee has experience using GitHub.

Richard needs to add instructions for signing up for the mailing list and a link to the meetings. Question: Should people just need to complete a form to attend these meetings, or will there be moderation in determining who can attend? James prefers we have more information about people (their organization, whether they are a hardware/software producer, whether they are a braille reader, where they are located [country], etc.)

Richard will draft an email message that will auto-reply to the person who completed the form, informing that person they’ve requested to join the initiative. Once the person confirms they do, in fact, want to join the group, the committee will be notified. We will let them know that this is a development group and that we expect them to have expertise in the area and to contribute. Once Richard drafts the message, James will review it and provide feedback before the message is finalized.

## Use Cases
Avneesh sent everyone via email the link to the Use Cases markdown file in the same thread as the GitHub repository link.

George talks about how you can clone the repo from GitHub on your computer and then have everything stored locally in an updatable way.

There is a use-case template Avneesh got from the publisher. Is this template okay, or do we need to modify it?

The group reviews the template and an example for the use case template. 

Use cases template: Once examples are added using the template, we can determine if it’s sufficient. Under the Scope statement, Richard recommends adding an explanatory statement.

For each use case, there will be an introduction (a statement that follows the template), the details of the use case, and a proposal for addressing the issue (if a proposal exists). Each use case will be housed in the Issue Tracker. Once a use case is discussed and finalized, it will be moved to the Use Cases file and the issue will be closed. 

To be able to post a new use case, you first need to register for GitHub. Make sure you send Avneesh your GitHub ID and/or your GitHub email so he can add you to the repository. You can set up notifications in GitHub so you can keep apprised of issues without having to log into GitHub. Avneesh has received GitHub IDs from the following:
Jennifer (sent hers just prior to the meeting), Richard, Matt, and Charles

If you are not comfortable using GitHub, you may put your use cases in a Word document or TXT file and email it to Avneesh, who will convert it to a GitHub issue. Once you create a GitHub account, any issues you submit will be associated with your account.

### Organizing Use Cases
Possible use case: “As a braille reader/braille display user, I want to move through my documents by heading so that I can navigate much more quickly through the document.”

Rather than being specific with the word “heading” in that use case (since you can replace that word with “paragraph,” or “table,” etc.) and ending up with numerous use cases involving quick navigation, you can instead create one use case for quick navigation and replace the word “heading” with “structural elements (e.g., heading, paragraph, table).” 

Currently, based on the problem statement, there are four types of use cases:
* internationalization
* quick navigation
* graphics
* line wrap/line length

Tamara asks if we should have a separate use case for following internal links and footnotes. Richard suggested we start a use case for this and then in the discussion determine if a second or third use case is needed.

James will write the navigation use case in the next day or two.

### Formatting use cases
William pointed out that when you open an issue in GitHub, there is already a template in place with markdown. You can replace the template text with your own wording. You’ll type the title in the Title field and the contents of the use case in Body field. You don’t have to use markup, but you can if you want.

* Title: A three–four-word description (basically, a hint for what’s in the body of the use case)
* Body: The details of the use case

Reminder: You may email your use cases to Avneesh if you are not comfortable using GitHub.

No need to provide labels or assign the issues to anyone. We’ll look into those details at a later date.

### Coordinating the work related to developing use cases
Volunteers? We need at least two people. These would be co-chairs/co-coordinators/co-leads.

#### What characteristics do we need in a co-chair?
* Since APH initiated this venture, it would make sense for an APH colleague to serve as one of the coordinators.
* We should include someone who produces/reads braille in a language other than English
* Here are other needs to consider when selecting co-leaders:
** They understand user needs.
** They understand processes.
** They have technical skills.
*** How technical do the co-leads mean to be? 
** We want to make sure this doesn’t appear to be a US/North America-focused initiative.

William volunteered to serve as co-lead. (Nicole thinks he’s the best bet for APH representation since he has more technical skills than she does.)

We will send a call for volunteers to serve in this role via the mailing list. Other people who are suitable for this role may surface as time passes. Anyone who volunteers now could, perhaps, plan to continue through the end of the calendar year. This doesn’t have to be a permanent commitment.

Aim to have volunteers in place within one week. That will give the volunteers time to get started and report back at the next meeting (two weeks from now).

End of agenda items.

## Additional discussion
Should we reach out to other stakeholders now? Yes, we should invite device manufacturers, braille production organizations, etc. Suggestions:
* HumanWare (William already invited)
* Dolphin (William already invited)
* Duxbury (William already invited)
* braille display manufacturers
* software developers
* braille producers
* braille standards organizations
** BANA (already involved)
** ICEB (already involved)
** Spanish Braille Commission (someone from the call already involved)
** World Braille Union
** World Braille Council (Avneesh planning to brief chair of the WBC about this project)
* What about tactile graphics (TG) producers to cover the TG piece of this standard?
** Lighthouse for the Blind (San Francisco)
** ViewPlus (John Gardiner’s company)

William will share the list of entities APH has already contacted. He will send an email to himself, blind-copying everyone, so he can maintain everyone’s confidentiality.

RE the TG side: We should keep TGs groups apprised of our efforts so they can get involved if they want to.

Charles LaPierre said they’d get in touch with Jim Allen and John Gardiner. 

Avneesh pointed out we need to be careful we don’t get so many people that we get bogged down in discussions of use cases. Everyone who is aligned with our objectives should be included and should be contributing. For example, if there are people who focus on paper TGs exclusively, they may not be suited for this group. We need to make the group’s objectives clear.

William: RE reaching out to a list of people anonymously: No one knows who’s on the list. Can we publicly say what entities have been invited so that it’s clear we’ve reached out to them and we don't potentially contact the same people multiple times? William has already contacted 60+ people from various organizations. Richard suggests that those on the call let William know who they’ve reached out to, and William can make sure they’re among those he’s contacted. Richard has already contacted some people; he will send William the info he wants William to share with them.

We could include progress reports in various newsletters, with a reference to [eBraille page](https://daisy.org/activities/projects/ebraille/). If people are into braille, they’ll hear about this initiative for sure.

What about sharing at TPAC W3C meetings coming up in a couple of weeks- to the Publishing Working Group? Avneesh thinks the Accessibility Task Force would be a good way for letting folks know about this. This is because we know that publishers will always prefer HTML format instead of pre-formatted braille. We need to educate publishers about why we need preformatted braille, why we need to put the braille in the markup. Educating them through the Accessibility Task Force is the better choice, rather than writing everyone individually. We need to be able to make progress...having too large a group at this early stage of defining use cases could interfere with progress. We can always add more people at a later stage.

When we’re ready to add more people, we need to brief them about what’s expected. If they are okay with those expectations, then they should be allowed to join.

# 2022-08-12 eBraille Problem Statement Use Cases

Present: Avneesh Singh, Richard Orme, Manfred Muchenberger, James Bowden, George ?, Judy ?, Jennifer Dunham, Scott LaBarre, Tamara Rorie, Anja Lehmann, Nicole Gaines, Basile Mignonneau, Francisco J. Martínez.

## Draft of problem statement
Avneesh is absent, so Richard is running the meeting. The plan is to get consensus about whether draft problem statement is good enough to move to the next stage. Everyone agreed to move forward with the meeting.

Changes made since the last meeting (these were mentioned in the email):
* Reference braille that is being read by a screen reader, dynamically converting the text to braille, versus reading transcribed and formatted braille where it isn’t going through a screen reader and braille-translation process. 
* Strengthen the language to explain that there isn’t a robust and sophisticated way to include graphics in text-based or digital-text formats at this time, but that this is something we can identify as being a problem that needs to be addressed.
* Drawing on the comment from James about confusion surrounding “standards”—are they technical standards or braille standards?—he referred to coding and the file format itself.
* Added the principal braille first; mainstream, refreshable braille; and considering but not limiting ourselves to low-powered devices.

### Regarding bullet 2
The statement now reads: “There is currently no standardized way for tactile graphics to be encoded for reading on digital devices in either text-based braille or digital-text formats.”

James Bowden said that the statement isn’t technically true but for the purposes of this document it is “absolutely sufficient.” (He said one can incorporate graphics into programs such as Duxbury, and they will accept certain file types.) Richard asked if his including the reference to “digital devices” is helpful in further distancing ourselves from “semi-approaches” that exist? James: Yes, the statement is sufficient as it is.

William said that if an embosser and a 20-cell braille display doesn’t support graphics, you can add alt text so that there’s something besides a just a blank space. This is not necessarily related to the problem statement, but he wants everyone to be aware and keep the information in mind when writing use cases.

### Regarding bullet 1:
James referred to the introductory paragraph. James: Could the next two paragraphs more strongly state that those are the two main ways—maybe by adding a “one” or “two” or “first” and “second.” Once Richard implements suggestion, the group agreed that that part of the statement would be acceptable.

Regarding the paragraph that begins, “An improved braille file type would also make it easier to share braille across international boundaries...”
Currently it reads, “A fixed file is locked to a specific region of the world due to standards and formatting practices.”

## Discussion
Manfred suggests (and Richard agrees) it should say, “The file formats that are in use today are locked to a specific region of the world due to differences in encoding, braille standards, and formatting practices.”

Francisco, James, Anja, James: The emphasis should be the encoding—not the formatting.

More questions. Is it the “a” file format or “the” file format (James), and is that always the case (Scott)? Would it be better to say “often...”?

Manfred: It’s also a question of whether we state only what we can solve. What prevents file-sharing internationally is encoding (one part), and there are differences in braille standards that are contradictory sometimes. Do we want to state that? Formatting isn’t as important, but it can sometimes prevent file-sharing in different countries, depending on the content. He agrees that “encoding” is the key word. James asked Manfred to elaborate what about differences in braille standards and braille formatting that prevents braille being shared.
* One formatting issue might be that your braille file is permanently set to 40 characters wide, but the embosser allows for only 30 characters.
* Manfred referred to issues related to music. He said that if someone in Switzerland receives a file from the US, they would just have to know what (for example) “dot 2” represents, since it means something different in Switzerland.
* James wanted to emphasize that he doesn’t mean to suggest that braille written in German needs to be understandable by someone who doesn’t speak German.
* William: Imagine a braille Utopia, where we are able to share files internationally because we all have a standardized file type, but the formatting could become an issue. It may also be problematic not to have a standard for formatting when you’re in a classroom.
* Anja said that when she was a student and had to read braille from other languages, she was told what the differences were, e.g. This issue of formatting may not be necessary to solve in this group since there are people who can help a student with understanding differences in formatting.
* James: if there’s a paper mismatch size, then that’s a problem (Anja agrees).
* Tamara: In print, format is not that big of a deal. We need to treat our blind students the same way—they need to learn to figure out differences in formatting, and it makes sense to start early.
* William: Print formatting seems to be the same. James disagrees. He referred to placement of page numbers, drop headers, etc. He said BANA has the strictest guidelines he’s ever encountered. 

Richard, incorporating what others in the meeting suggested, said the paragraph now begins with, “An improved braille file type would also make it easier to share braille across international boundaries.” The second sentence expands on that, and the next sentences explain why it’s relevant and why it needs to be addressed. The entire section now reads:

“The file formats that are in use today are often usable only in a specific region of the world due to differences in braille encoding and formatting. This compounds a key problem in the field: There aren’t enough braille transcribers and if braille could be shared throughout the world, the supply of braille available to individual readers would go up and that would also bring the cost down.”

Scott (who self-proclaimed he is not a braille expert) said that wording makes sense to him. 

## Principles
### Braille First
Manfred commented on the principle “Braille first: The focus is on finding a modern solution for distributing information to be read as braille.” He recommends saying instead, “braille users first,” because “braille first” implies paper braille rather than other forms of braille.

George questioned the use of the word “encoding” here because the encoding is not the first thing. It’s just that the product delivered to the end user needs to be encoded.

There was brief discussion about whether the dots were or were not in the file or if they should be referred to as “representative of dots.”

Avneesh: Do we agree that the policy should be aligned with the mainstream?

Manfred referred to two paragraphs before the section that begins, “That should become the new encoding standard.” Isn’t that the braille file standard, not just the encoding? The group agreed it should be the “braille file standard.”

The sentence now reads, “The new braille file format should be based as much as possible on existing specifications, and if it is found that an existing file type can solve these problems then that should become the new braille file standard.”

### The next principle: giving higher priority to refreshable-braille use cases
Avneesh said that while the group agrees that refreshable-braille use cases take higher priority now, but that it is possible that embossed braille will need to be the first priority two or three months from now. The principle says that if such a conflict surfaces, we will give more priority to the refreshable braille displays. James: The reason for that was the “‘navigation thing’, which is not critical at all in embossed braille but is of big importance if you’re on a braille display.”

Scott asked Jennifer Dunham—"NFB’s braille guru”—to join the group. She knows pretty much everything about braille standards and is also highly competent with technology. She will sometimes be the NFB rep on these calls.

Low-cost, low-power braille displays
We need to make sure that the braille standard works with low-cost, low-power braille displays, such as the Orbit Reader.

George: By “low-powered” do we mean single-line? James: No. We mean computer hardware capability. For example, the Orbit Reader has limited onboard memory and a low-power processor—it’s not a full Linux-based system. It doesn’t have the capacity to unzip files, e.g. Canute is another example. James asked if the Canute is a raspberry pi. There’s also the limitation in parsing power.

Manfred: Is aware there are different braille displays, where some are standalone and some work only with a screen reader. Some of the standalones can read only text, (e.g, some ePUBs); there’s a big variation. The group agreed that we will aim to ensure the braille file standard works with these low-power devices, but it’s possible we cannot support all of them.

Someone asked if we would complicate things if the wording “low-computing-power devices.”

Scott: The problem is with the word “power,” and he recommends saying “less sophisticated” instead. James: How about “low power (memory, processor, etc.).” Avneesh agreed with James’s wording. Tamara said “less sophisticated” would be better, and Avneesh suggested: “less sophisticated (low memory, low processing power).” Avneesh and Anja agreed that “less sophisticated” is better for non-native English speakers.

Richard: Less sophisticated devices, but not limited by them. James: also knock out “affordable.” Richard: some of that relates to age. Tamara recommended that we use a footnote to explain this instead, so the language doesn’t clutter up the main document.

Richard: Here’s his understanding of the discussion: consider less sophisticated devices but not be limited by them.
“We will note that some of the less sophisticated braille devices (e.g., low memory or processing power) would not be able to natively handle more sophisticated file formats; this can be explored and discussed in later stages.”

Richard: Currently the heading is “Problem Statement.” APH has coined this the “eBRF,” but he’s wondering if “ebraille” would be better, or if we shouldn’t get stuck on this distinction. George: eBRF is too limiting... how about “electronic” or “digital” braille. William: “Braille File Problem Statement”? James: “Electronic Braille Problem Statement”? Avneesh: This is braille on electronic devices, not interactive.

Richard: How about “Electronic Braille File Formats Problem Statement”? Group agreed yes.

Basile: Does saying “electronic braille” limit us since it doesn’t include paper braille?

The heading will read: “Braille File Formats Problem Statement.”

## Next Steps
Avneesh: Do we need email approval from the board/group, or do we have the authority to move forward? Scott: The motion from the board was broad enough to permit us to keep moving forward. Richard: Agreed.

The next step is use cases. Richard: When we get to that phase, are we ready to expand the core group to include others who might be interested in working on the use cases (folk who create braille-production software or devices)?

Richard: Initially, we were going to start this discussion with a smaller group that would draft the problem statement. Do we now want to share the problem statement with other groups, such as device manufacturers, Duxbury, Bookshare, ABC, Global Book Service, etc., and ask them for their feedback?

Avneesh: We start by having device manufacturers join, then we begin the work, and then we have others join as we go along. We shouldn’t wait to start moving forward until everyone joins.

George: When considering the scope of work, use cases that are inappropropriate are also important. The graphics file format would be useable inside the standard that we’re working on, but it would also be useful in an ePUB. You could deliver a refreshable braille/tactile unit in addition to a normal ePUB, but that will probably fall out of our use-case development.

Avneesh: The purpose of the use cases is to narrow down the scope, so we can focus on those with the highest priority.

### Summary of next steps:
* Richard will
** send the problem statement to the board, so people nominated by the board can join
*** deadline for providing further comments on the problem statement: week of 08/15/2022.
*** Currently, Richard has the only copy of the problem statement. Where does the group want to house the problem statement? Avneesh: GitHub and the DAISY website.
**** It will be posted on GitHub. And, because we want this to be a public document, it will be copied to the DAISY website.
*** We should invite at this early stage device manufacturers, then people can continue to join gradually and we will develop use cases as we move along. Richard and Nicole agree with this plan.
*** More info on how to use GitHub will be shared via the mailing list.
* Avneesh will set up the repository. Format: GitHub and HTML, including creating a template that you can fill out.
** Contact George if you have questions about using GitHub (he’s been working in it for about six months).
** George: W3C has documentation on how to use it.

Avneesh acknowledged APH for taking the initiative and starting the problem statement. William thanked the group for their help too.

Meetings: 2nd and 4th Tuesdays of each month. Next meeting: August 23 at 14:00 UTC (7:00 a.m. Pacific). Richard will send a calendar invite for the next four meetings.

# 2022-7-25 eBraille Working Group

In Attendance: Avneesh Singh, Richard Orme, Anja Lehmnan, James Bowden, Greg Stilson, George Kerscher, Thomas Kahlisch, Tamera Rory, Basile Mignonneau, Charles LaPierre, Davy Kager, Flavia Kippele, Manfred Muchenberger

Avneesh invited all to introduce themselves.

Avneesh reviewed group’s last “very productive” meeting and invited Richard to explain changes made to the problem statement. Richard shared his screen to address changes in problem statement document; problem statement should not only cover BRF but also .brl, .bra, and .pef. They replaced all references to BRF with text-based braille formats. This makes the statement more relevant to a wider audience of organizations by expanding context to include text-based braille formats and digital-text file formats.

The third change was clarification on international sharing. It emerged in discussion that this issue was related to braille in text-based formats which are locked to regions because of different braille standards. Separating content from presentation was important, and this is clarified in problem statement.

The fourth change was to bring together benefits of producing a solution to this problem and try to capture these in navigation, reflow, ability to include graphics, and improved international sharing. Benefits are not only for multi-line braille displays but also for single line displays. 
Avneesh – Are all of us happy with the incorporation of this text? Any questions or do we want to improve it further? 

Flavia said that DAISY consortium is making the effort to go into mainstream formats. Now we want to create a new standard for braille, but in the context part of paper, we should add something to come in line with DC’s strategy to find enlargement of standard format (preferred to defining a new specific format). Avneesh said this can be added to the principles section.

James suggested adding a bullet point about graphics to bulleted list in the Issue section. Graphics is a limitation in current text-based braille formats. He also proposed changing the wording of the third point about braille standards from “ASCII encoding” to “braille encoding.” Braille standards are not what we’re talking about; we’re talking about how characters are encoded in file. Finally, he recalled that the document mentions using mainstream formats where possible per Flavia’s comment. George agreed with making these changes.

Richard volunteered to review the wording throughout the document to ensure the use of “standard” is not confused with “braille standard.” He will substitute the word “encoding” for clarity. 

Manfred said it is not clear which users are supposed to use this standard, especially regarding graphics. Do we really want to have graphics? And one standard? James replied that quick navigation is the major reason why a user would want this new format. With our new format, it will be possible to jump to next header or chapter. This is the biggest improvement for braille display users. Current hardware can’t take full advantage of graphics, but embossers and upcoming tech will.

Manfred asked if the intention is to have users print reading materials. James responded that is one possibility, but they can also be used on a braille display. Greg Stilson mentioned that APH is the largest provider of braille textbooks in the US, and these are other offered in difficult-to-read braille files (without any formatting) or as embossed braille. With this new standard, we would be able to offer the user choices. The eBRF would allow navigation and formatting even for single-line braille displays. Avneesh added that this problem statement is aspirational (not set in stone), but we will have to make decisions about these topics as we move further into development.
 
Charles asked what exactly is a BRF and wants to add a section to problem statement in defense of why users need the .eBRF. Why can’t the device itself translate the text into braille? James replied that we could add a glossary at the end with definitions of different file types. He also suggested adding the word “current” to modify “existing file types.” He explained existing file formats are text-only (unable to carry semantic markup or formatting). If a braille file is meant for a 40-cell display but is read on a 20-cell display, there are big problems with format. There are also issues with dot-combinations in international sharing. Graphics also cannot exist in a plain .txt file. A .pef allows semantic mark-up. Avneesh asked why it would not be sufficient to use EPUB or HTML files for a refreshable braille device. James explained there are two reasons: firstly, it is because it is in a print-first format, and secondly, there are issues with copyright.
 
Richard added that while existing digital formats offer navigation, reflow, and text-to-speech, they do not preserve spatial formatting of braille, and translators cannot specify characters to be used. Richard noted that they had not talked about copyright and asked if his paragraph in the context section was sufficient. Avneesh asked if the paragraph is more appealing to a braille expert but not to a novice. The document is supposed to answer questions like the one Charles asked. Charles asked if we need to talk about other types of braille hardware in the document, and Avneesh said they would address issues like that in the use case stage.

Richard noted that both Flavia’s and Charles’ questions both pertained to why digital braille files rendered on braille displays are insufficient. This transcriber piece hasn’t come through strong enough. We need to strengthen the case around loss of formatted braille.

Greg asked if there is space in the document where we can build in existing use cases as examples of problems for everyday users. Avneesh reiterated the objective of the problem statement is to ensure all our needs and expectations are identified, not to be a perfect document. Efforts may be better directed elsewhere.

Flavia agrees that we should not overload the problem statement document. She asked for whom is this paper? Is it for this group or the DAISY board? The audience will inform how much detail we need to include. Flavia asked why the quick navigation is the most important feature. James clarified he had only meant that was most important in the context of braille displays. With any existing braille files, you cannot jump to the next heading or navigate to a certain page on braille displays. Flavia agrees with that but asked if we all agree on priorities and if so, should they be outlined in the problem statement or should we address this later? Avneesh highlighted the four high priorities agreed upon at last meeting (navigation, graphics, reflow, internationalization). Flavia asked if we must fulfill all four priorities and in what order. James explained that all four of these issues are well achievable. These are expressed in the paper as benefits.

George specified that we are not laying out requirements for new specification or including use cases in the problem statement document. If you’re “converting the text on the fly”, existing specifications (EPUB, HTML) do a pretty good job. However, we don’t have the ability to preserve formatting or to include graphics on a refreshable braille display. That kind of file could be embedded in an EPUB if it was standardized (as a details element) that could be shown on demand. We do need to answer questions like Flavia’s in the future. 

Richard explained that we did not include principles we’ve discussed in the problem statement document, including braille-first file formats, prioritizing digital braille over embossed braille, and not limiting the new standard to the simplest technology. In this meeting, Flavia raised the question whether we should have a principle which talks about the use of mainstream formats. Richard said this is a good fourth thing to add to the list. Avneesh asked that we make the principles very clear and visible. 

Richard suggested that we may consider adding a use case to clarify why existing formats are not sufficient. 

James pointed out that a mainstream screen reader cannot translate music or many other formats. There are cases where braille-first is vital. If you start shipping out ordinary EPUB files to average users, which could be used to recreate a commercial product, this could be a copyright problem. If file is braille-first, these problems disappear.

Avneesh asked if we wanted to add something about HTML and EPUB to the first paragraph. Flavia responded no but identified a contradiction between existing standards and braille-first which we must address. A novel is much easier than a textbook. Manfred explained this is different in each country. He mentioned George wanted to be able to listen to text and read it on his braille display. He suggested a file with options (braille or printed text), but how could we listen to the text if there is only braille? Avneesh said they are excluding technical challenges from the problem statement. Reading the text aloud is out of scope of this document. Manfred asked if this will be important from a user perspective, and the group replied that the issue will be addressed later in use studies.
 
Charles impressed the importance of potential copyright issues. Avneesh mentioned copyright is different in each country and suggested we not address it in the first step. Basile expressed concern about having the EPUB under the BRF. James said that the hope is there will be a simple “Save As” option. 
Avneesh asked if there is anything else we should be doing. Richard mentioned he has added notes to the document throughout the meeting. Richard said that the file type should be able to be translated by Duxbury. We want to incorporate semantic mark-up in file type. Richard will send out link to document so others can make further improvements.
 
Question – do we need to add a section clarifying audience of the document?

Avneesh says we should have this in our understanding. Greg explained that examples of when these changes will be relevant could help bolster our arguments to those who don’t know much about braille.

Richard wants to make the base text as good as possible but add stand-out text boxes that tell a story. It is clear that the document is not explaining the problem as effectively as we had hoped. We can collaborate on this document on the cloud (so we can work on it outside of meetings).
 
Tamera works for NLS and suggested the more descriptive information be included in an appendix. If we continue to add to the length to the document, no one will read it. Additional appendices can be added as needed.
 
Richard said we should have the document “good enough” at next meeting and move conversation to next stage.

The group decided when to meet next.

# 2022-7-15 DAISY eBraille Meeting

In Attendance:
* Richard Orme—DAISY Consortium Chief Exec (UK)
* George Kerscher —DAISY Consortium Chief Innovations Officer, part-time employee of Benetech (Missoula, Montana)
* Nicole Gaines—APH Nimas Project Director, Director of Instructional Materials Access Center (NIMAC) (Louisville, Kentucky)
* Tamara Rorie—National Library Service and BANA rep
* William Freeman—APH Tactile Technology Product Manager (braille technology, accessibility testing)
* Thomas Kahlisch–DAISY rep (Germany)
* Francisco Martinez—National Organization of Spanish Blind Persons, DAISY board member (Madrid, Spain)
* Nicolas Pavie- Software Engineer, Braillenet  
* James Bowden—RNIB, background in software and braille translation (UK)
* Davie Krager— Dedicon, Product manager for text and digital products (Netherlands)
* Greg Stilson—APH Director of Global Technology Innovation (Louisville, Kentucky)
* Avneesh Singh—DAISY

## Problem Statement

Avneesh: Goal is to review the problem statement (PS) put together by APH (he complimented the statement) to make sure everyone is in sync about what this initiative is about. He and Richard are co-facilitators. Richard will be editing the PS document live.

George: RE improving the braille ready files (BRF) to include navigation markup: The need is clear, especially now that refreshable braille displays are dropping in price. Will there be a specification for graphics to be used on these devices? Can they use JPEG and SVG? 

Greg: There is not a true electronic graphics standard for dynamic refreshable displays yet. APH is working on an initiative for this, but they want to start with electronic braille. eBRF can work with JPEGs and SVGs. This may need to be clarified in the PS. The goal is to replicate the “textbook scenario,” meaning we want tactile graphics artists create the tactile graphics.

James: PS boils down to four areas:
* Navigation
* Graphics
* Reflowing of text
* Internationalization

The priority level of each varies. If you’re using refreshable braille, then navigation is the most important one.

Thomas: There’s a lot of information missing from the BRF. DAISY uses ePUB 3 because it’s a common format and you can put in the accessibility information; they think it would help to put an additional layer in the ePUB 3 to include braille. How do you do this? Will it be a direct extension to the braille displays? Can braille display producers provide this for the ePUB 3?

Avneesh: The last part of the PS says that we will use existing formatting to the extent possible, so this is already being considered. 

RE the high-level statement: At another stage we will put things in ePUB 3 and Access HTML, but for now should we focus on the four parts of the PS noted above? (Thomas agrees.)

Richard: Rephrasing the context around this issue of ePUB 3 and HTML 5 may make it clearer that it is part of the overall objective. Suggested that having the BRF as the starting point shouldn’t be pressed so strongly at this point since we have other areas we want to address too. Also looking for markup, navigation, graphics, and internationalization. Want to bring down the prominence of BRF.

Davie: Speaking for the Netherlands and possibly Belgium, BRF is not used at all. They use portable embosser format (PEF) for embossers, when in digital format, they send customers the ePUB and have their screen reader translate it into braille. That way, the customer can use text-to-speech if they prefer. The Netherlands doesn’t have contracted braille or super-complicated rules (compared to the strict structuring rules that BANA requires). He would like it if the ePUB could support tactile graphics so they can be included with the braille. Question: Including tactile graphics makes sense, but what in braille can a screen reader not read for you? Can something be added to the PS to clarify the difference here?

Nicole: BRF is really important in the US. William agrees, and adds that APH’s thinking was a braille-first standard.

Greg: A screen reader can read all of the braille, but it cannot read the formatting. APH is looking for a format that will indicate spatial orientation, which is important for math (e.g., long division, matrices) and science concepts. He would like there to be spatial tags so the transcriber can format and make decisions on behalf of the user in order to ensure the braille looks proper. For example, in math and science, it is helpful to make it clear when there are columns so that the screen reader can read the formatting correctly.

Avneesh recommends that we say that BRF is “one of the popular” braille formats and not “the” braille format?

Francisco: When he first read the PS, he immediately assumed this was not the document/initiative for him because BRF is not the format he uses (nor is all of Europe). In Spain, they use a text file with ASCII characters, which has all of the problems described in the PS. To make the PS more universal, it would be better to call them text-based braille files, since every country has its own text-based format. If we want to make this available to people across the world, we need to make sure that all formats are covered—not just BRF.

One thing that is missing from the list of problem areas are PEF files, because regardless of the character set they use, they will be able to print the file.

It is suggested that we would like to combine the advantages of electronic and embossable braille so people across the globe can use it.

Avneesh: Would instead suggests we reformat the statement to specify the specific features we want. 

James: The point of internationalization is covered in the PS as far as he is concerned. The advantage of a PEF file over a BRF file is that it uses Unicode braille characters rather than country-specific ASCII encoding—those are clashing requirements: Asks Thomas to clarify that he would like the new file format to emboss exactly as it’s intended on any embosser. James asserts that that clashes directly with the premise that you want to reflow the text on whatever size your line length is.

Avneesh: This has been a discussion with the technical team, as well, during early conversations with APH. It would be difficult to have reflowable text with embossing in the same file format. We can wait until later to determine if we can put them in the same format or if we need to split them. Is having one file format that does both something that we want to achieve? This is something that is currently in the PS, but perhaps not strongly.

James: The question is whether your focus is on embossing or refreshable braille. Which is our priority?

William: The creator of the file would specify page size, line lengths, number of lines, etc. You will still have the option to reflow it. This would be useful in a classroom or testing situation, where you don’t want the student to be able to manipulate line lengths; you want them using an absolute standard that could be read by the reading software. 

Thomas said that the problem of embossing has already been solved with PEF files. The problem we’re addressing in this initiative is the dynamic reading of braille.

James disagrees. There is a problem with a embossing. He gave an example of 40 x 25 embossing, which is standard in the US but not in the UK. He thinks reflowing text for embossing is important. 

Avneesh (bringing the group’s attention back to the first line): Can we soften this line so we don’t inadvertently discourage people from continuing to read the document?

Richard: Rather than specifically talking about BRF, he would like to focus on people who access braille via different file formats. Note that these file formats do not provide all of the features they want with digital braille—navigation, semantic markup, support for graphics, internationalization, and preservation of formatting information.

The first line currently reads, “The current braille file standard...”. He proposes we change it to: “Current braille file standards, such as the popular braille-ready file (BRF) format and portable embosser format (PEF) are used to create...”

It is suggested that doesn’t address those who read braille via text-based formats, such as ePUB, because of the probable loss of formatting. Ashneesh agrees we should address this shortcoming in that opening sentence.

Davy brought up UEB, which is not easy to automatically transcribe. In the Netherlands, they do not provide these formatting details, i.e., they don’t transcribe; rather, they give them the basic braille and expect them to figure out the formatting. 

Richard doesn’t think this is a UEB issue at all. Asked Davie what they do about braille music, because there have to be braille characters.

Davie: Currently only provides on braille on paper but would like to be able to have digital music braille. While you can put Unicode braille in an ePUB, it’s not the best option. That would be a good use case for the Netherlands; most people there are used to just getting text and using computer braille.

James: Can envisage titles that are mainly text-based but still have formatted braille, such as tables, maths, and music.

William: Was thinking braille-first but is intrigued by a mixed format. This needs to be addressed with the PS.

Greg: Suggested we discuss the formats used to make hard-copy braille, its history and shortcomings, in the first paragraph of the PS. Then, in the second paragraph, note the benefits of text-based braille, such as ePUB—i.e., users have access to markup etc.—but then also identify the problem that exists when one is using a screen reader that is translating the braille.

James: Two other issues with using the screen reader to do the translations: 1) will only do a default translation. This is fine 90% of the time, but there are always special cases—e.g., learning material where you want to use contractions. 2) Copyright holders get anxious about copyright, unless it’s a specialized format such as braille first format. Thomas said it’s important to have additional rendering in the ePUB, because then it differs from the standard, commercial ePUB.

George: Lloyd Rasmussen successfully converted ePUB text to grade 2 braille. The group will need to take into consideration whether you lose text-to-speech capabilities in this scenario.

Richard summarized what the first two paragraphs should cover: Paragraph 1: text-based braille formats used for embossing and the associated the shortcomings. Paragraph 2: text-based formats, including its advantages (such as navigation) and disadvantages (such as when you’re using a screen reader solution, because you lose formatting and other choices that are made by the transcriber).

Greg suggested saying in the second paragraph, “today’s text-based mainstream standards” to clarify we’re talking about more of the publisher standards. James suggested “print-based” standard, and Greg agreed.

Avneesh, who’s coming from the standards world, is not familiar with the term “print-based standard.” 

James: Using the word “print” suggests it will end up on paper—but here we’re talking about digital text.

Richard: How about: “mainstream files containing text, e.g., ePUB.” He recommends giving examples for both scenarios so that we can broaden the options, since not everyone uses BRF. Other formats include BRA, BRL, and PEF file formats. Examples for the second paragraph: ePUB, HTML, and DOCX.

Avneesh: In the first bullet point, should we replace BRF with “the traditional embosser formats”? William says yes.

Avneesh: Which is the higher priority—reflowable or embosser?

Greg: Initially, APH prioritized digital braille because markup, navigation, etc. are missing from today’s standards. They are relevant with digital braille, less relevant with embossing. He’s fine with both being of equal priority.

Davy said there are two aspects that fall together: 1) whether you want the exact same braille dots to appear regardless of where in the world you read the braille and 2) whether you want to have exact formatting, which is important for embossing, mathematics, and the other listed examples.

Richard: Bear in mind that the braille displays in use today may not be in use tomorrow Also, we need to keep multi-line braille displays in mind.

James: Four priorities again: 1) Internationalization: This is equally important on embossing and on digital braille, and we want to make sure the dots that are intended come out for the end user. 2) Navigation: This is important for “soft” braille, but not at all important for embossing 2-1-2 soft braille. 3) Graphics: It’s equally important, if your hardware is capable, whether for soft braille and for embossing 3-2 to digital. 4) Reflowable text is equally important. You want to make optimal use of your line length, 4-3 to digital.

Davy suggested a fifth priority—semantics, which would cover things like italics. James asserted that semantics, which isn’t currently in the PS, is the same thing as navigation. The advantage of marking italics (and the like) would be that you could show/hide some aspects of the document. One would have to think very carefully about what to show or hide, because complicating things like this would start to “get very, very interesting difficult situations very quickly,” but it’s an interesting possibility. It’s 5-4 to digital.

Avneesh: Semantics is important in the publishing industry, e.g., for bibliographies, glossaries, dedications, etc. Thomas said that semantics are important sometimes but not important other times. As a blind user, they said it would be important to know if they were reading a glossary or if they were reading the body of the document.

Avneesh: Is it a high priority for the first iteration of the standard? 

James: It’s included as a current provision in digital text-based formats, such as HTML and DOCX. Suggested this is something whose priority could be determined once we begin work on Stage 2—the use cases. Semantics is part of navigation. Example: You can’t jump to the next table if tables aren’t marked as such.

Davy said navigation derives from semantics.

Richard said we’ve talked about the advantages of the text-based braille formats, in that they preserve the choices the transcriber makes. And we have the advantage of the digital text-based formats, which enables one to choose what Davie mentioned, e.g., what code is used. We need something that has the advantages of both choices.

Avneesh: What does the group think about text-to-speech, which George mentioned? Do we want it in the PS?

Thomas said that our target is braille—not speech output. James agrees. He believes this should be a braille-first standard.

Davy said RE text-to-speech: With ePUB you can read either way, but you don’t get fantastic braille. Later in a technical stage, we could discuss a multi-layer, where you have multiple versions (e.g., print, online, small screen, and braille) and can switch between them, but they agree this is not in the scope of the PS.

Avneesh: Are there views on the priority of using this file format for embossing?

Greg: The goal is to cover both reflowable and embossable braille; however, reflowable braille is the first priority.

James: “One could almost say that to emboss the file, we take the reflowable text, reflow it for particular line widths, and then emboss it.”

Thomas: “The highest priority is to improve the reading in a digital way, but we also need to have a concept to emboss this format.”

Richard is just “catching the points” in the following bullets; he will polish them later. Priorities:
* braille-first: Whilst there may be some advantages that come from text, the focus is always on the braille reading experience.
* Both reflowable and embossable braille are in scope, but the first priority is reflowable digital braille.

Avneesh: Asked William and Greg if, from APH’s perspective, the BRF file is locked to one region of the world or if it is more for formatting?

William: It’s both formatting and encoding, i.e., using ASCII instead of an international standard like Unicode but also the formatting. James: ASCII is used across the English-speaking world. William: But the formatting is still very different.

James, addressing Greg and William, and coming back to the formatting question:

James does not it matter if the file can be reformatted between, say, the UK and Germany?

William suggests that if we could have a shared language for the markup, we could have the presentation vary based on what braille region the reader is in. In the original drafts, this was done using CSS and that needs to be fleshed out still.

James asks, what about braille music? It would be hard to reformat that.

Thomas responds that this can not be easily done and that it would be easier to retranscribe the file.

William asks do we want to make it clear in the PS that there are numerous issues that we’re not able to resolve with reformatting but that we’ll solve as many as we can?

James: There are cases both for and against reformatting, and both are valid.

Avneesh: Should we address this when we get to the use cases?

Thomas said it’s important to be clear as soon as possible about what we can expect to do with these file formats. They said that James and Thomas’s example of music is both extreme and not very common. They said formatting is really, really important in maths, science, learning exercises, etc. Are we talking about plain text? More than plain text? It is important to specify this really, really soon.

James, returning to the subject of braille dots first: thinks it would be out of scope to take, for example, some English text in UEB to retranscribe that on the fly as Nemeth and another literary code.

Francisco asks what can we do when we talk about reflowing the text? The size of the line is very important. If you change that into just plain text, it may work out fine, but with certain books, it may be a problem. Have to be clear about what kind of text we expect to use for these files. Will it be good for any kind of text or any kind of book.

Avneesh: The main question we should ask as we proceed is what will this improve for the end user?

James defined flowable versus reflowable text again.

Thomas said but we won’t change Nemeth code into another code.

Francisco said this is different than localization; they defined localization—meaning if they send this file to someone in another region of the world, they’ll still be able to read it. James added “the same dots.”

Richard, per Francisco’s comment: This is not limited to text-based materials, just that there should be formatted braille and the formatting should be retained.

Francisco mentioned that graphics are not reflowable, so we would probably lose the graphics.

James: Graphics can come as re-scalable, but not reflowable. In some cases, you want to be able to rescale an image, but in others you do not want to do that.

Nicole, circling back to where APH began: The core use case we’re looking for is providing K-12 instructional materials in a multi-line braille display with graphics that are integrated and re-scalable. She referred to a project APH is working on where students would be able to zoom in and out of graphics, so the scalability issue is really important for use cases for APH.

Greg: It depends on the type of graphic. For those created by a TG artist, we don’t want the student to zoom in because we want the student to learn about the TG at the size provided. However, you do want them to be able to rescale a PNG file or other file type, where reading it at a particular scale is not important.

Davy from the Netherlands: Graphics integration is the buy-in for the Netherlands.

Avneesh: There is a paragraph about providing graphics in a multi-line braille display. Do we want to specify where graphics are important, such as in science, maths, arts, and educational materials? Richard: we could add a list that gives examples of areas where graphics are needed, then talk about the advantages to end user.

James: Another thing to consider, possibly not for this meeting, is the usage of graphics. There would have to be a default when you emboss. Says we need to include a list of applicable situations, e.g., curricular areas and access to graphics.

Avneesh: What benefit would this file format be on a single-line braille display? It would be helpful for navigation, reflowable text, and internationalization. There’s disagreement on this point about whether this needs to be mentioned in the PS (con: Thomas, pro: Tamara, Richard).

Richard: What computing power would be needed?

Avneesh: Right now there are braille displays that can only open plain txt files.

James mentions you can make a plain text file with semantic information, you just use control codes.

James: We need hardware manufacturers, software developers, and braille-production agencies to be on board with this initiative.

William: Someone recommended we include simpler, text-based formats in the zipped bundle (BRF, PEF, etc.), so ways older devices can support this file format in the interim, until we transition to this being the main file format. James: You’ve already blown older displays out the window, because they don’t have the processing power needed. Avneesh: Does this need to be added as a “good to have” option? James: We might constrain ourselves if we include this. Richard: This is a question to be answered, rather than something that needs to be part of the PS. We need to ensure that we don't constrain ourselves to older hardware and that is generally agreed upon.

## Next steps:
* Richard will incorporate everything into a new PS document. 
* We need to have another conversation about this following those changes.
* Meet on July 25.


