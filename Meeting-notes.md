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

# 25 July 2022 eBraille Working Group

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


