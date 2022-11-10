Meeting notes will be added to this wiki page. Plan is to add them after each meeting but there's some catch up that needs to be done. New meetings will always be an h1.

# DAISY eBraille Meeting September 20, 2022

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

# DAISY eBraille Meeting July 15th, 2022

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


