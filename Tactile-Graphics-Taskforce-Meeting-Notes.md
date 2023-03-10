# 2023-3-7 Tactile Graphics Task Force Meeting

Attendees: Ashley Nashleanas, George Kerscher, Venkatesh, Dan Gardner, Andrew Flatres, Avneesh Singh, Danielle Montour, Michael Ryan Hunsaker, Sarah Bradley, Susan Osterhaus, Svetlana Vasilyeva, Tkáčik Michal, and William Freeman

William introduces the goals. He mentions that we shouldn't hold our feature list to what is currently possible. We should shoot for the moon. We can figure out later what is possible.

Michael agrees that the goals are adequate.

Venkatesh feels that two file types might be too limiting. He mentions that there are about half a dozen possible file types. Andrew agrees that two is very limited but we need to focus ourselves. He mentions PDFs are a common file type in the US. Ashley asks, are their places where we want to involve other people and how would we want to involve other people? Are there things that could be maybe things that the main group could do but because they are doing their job, that it might be necessary to have other people step in. Who besides the main group and at what points in time should they be involved. It is agreed that this is a good point and that we probably should think about how other experts may be able to assist our efforts as we approach each piece.

William suggests we recommend two as a minimum and then any additional file types could be included as optional with reasons for why they are recommended.

Michael talks about how SVG is easy to zoom and its possible to resize while keeping the braille in the correct location.

William mentions how we can't forget paper too. Could a graphic be resized for a different size of paper or represented in a different way. Dan comments on this to say that they don't tend to worry about the file type. The easiest one for Dan to mix it all is Word (DOCX) and he questions who would want to support DOCX as an open format.

William recommends changing from "at least" to "a minimum" and the group generally agrees so the change is made.

Discussion then moves to timelines as no one has anything that they would like to add. We need to establish what we want first and then our recommendations are two parts of the same piece and 

George mentions that image share has a couple thousands and that we could grab some examples from there. Venkatesh mentions the TGIL, and that they have PDF and PRN and those could serve as examples. He then adds web content points the way that a lot of the source of graphics could be, and trying to collect samples is a good idea. William asks Michael about what SVG graphics he has seen. Michael says it is easy enough to take a PRN and turn it into an SVG. But the challenge will be what is actually indicative of what is being used, like a map versus a bar graph or an image of an animal.

Danielle mentions that they have a braille and talking book library and they have a wide range of production methods for graphics and hand coding graphics and that coding hygiene going into something like Illustrator is not great. And she suggests that we might want to bookmark that since the end result will look good but the backend will be ugly. They have some SVGs that they have handmade, and she could share those. Illustrator to SVG conversions are really ugly and are hard to edit manually. George mentions how having clean files is good and you run into the same thing going from Word to EPUB and the files look clean unlike what you can get going. Maybe we could recommend tools that give good clean code.

Dan says setting the standard of objects that you can put labels on or keeping text as text instead of keeping it as a bunch of arcs. More than the file type is the method of what is inside the file. Having access to insertables will be very important and will be necessary.

George asks is there an authoring tool that does a good job of providing good code?

William says this sounds like another goal? What authoring tools exist, how are they being used, what features exist, and what is actually being used? Dan says that any tool could be taught to do what we need, so it's a chicken and egg thing.

Susan says the three transcribers on the BANA Tactile Graphics Committee use Corel Draw but that some don't have access to that. The rest, teachers and such, that tends to not be available and they would use something.

Danielle adds too that financial accessibility and accessibility to folks that are blind.

Dan adds that there is this group using Corel Draw but then there are also Adobe Illustrator, used at San Francisco Lighthouse.

William ask if considering authoring tools as one of our goals.

Avneesh says that we need to recommend file types to the main committee, and that we need to have the basic features and which are being met by main file types and which have the broadest implementation both in reading and authoring, and the second channel is more of a horizon what are the more exciting features that we want to have and advance the format. He suggests start from the first channel and then pursue the second channel.

George asks why not just copy what the EPUB standard currently support, which is SVG, JPG, PNG, and WEBP (?), a new file format that is like PNG but a little smaller? Avneesh asks are the multiline displays and embossers supporting these? Are there ways to make these file types?

Avneesh also adds that mapping all of this to EPUB because the EPUB reading system is based on browsers, so reading devices do not have to do much but this could be complicated for multiline and embosser software. George says that we're going to have to make sure that we can convert those formats into whatever we identify as the target format because the requirement to convert existing content into this file format. So if we can convert JPG into SVG, which is done all the time.

Andrew asks, what are the most known file types that are being used today? Andrew says PDF and worries if we're not including PDF in the MVP then we're maybe going in the wrong direction.

Michael says he sees a lot of PDF because you can use it with different thermoforms or VP embossers very efficiently to get an embossed tactile graphic. After that it is the Tiger Software Suite in Word and some have started using Firebird with the PageBlaster. He thinks to some extent we reinvent the wheel rather than seeking out what already exists.

Michal says they use SVG, with QuickTac, import into Duxbury, and then reproducing with high-capacity embossers. He says swelling paper is not good for adults. If we want to speak only about the dot graphics, he doesn't know how well a graphic for swelling paper can be recoded into a dot graphic.

Danielle says that at the library is that they will print SVG and then run that swell paper through the PIAF.

Svetlana says they use SVG and PRN.

Susan says some of her work she mainly use PDF and they use that on swell touch or PIAF or DOCX that they can use on a Tiger embosser. BANA Guidelines address font size and most of the guidelines are for swell-touch paper or tiger graphics.

Venkatesh's perspective from a consumer, says he sees a lot of JPGs. Svetlana agrees on seeing a lot of JPG. Dan says he struggles with JPG because it is pre-flattened and says you have to import it to cover up or make any changes and that he prefers getting something else.

Venkatesh also mentions formal or professional producers versus more casual creators and picked up pictures from the web and tried to put it into a document and they will take whatever there is and being able to accommodate that kind of use case. Dan also asks about proprietary file types. What do you do with those?

Michal asks about JPG, PDF, SVG, are we talking only about graphics that are made of dots? Or are we talking lines? He wants to make sure we don't forget about dots. Dan thinks any of these file formats are all in standard lines if you want to hand place the dots, the lower level tools are more likely and lower level file formats. Only TactileView lets you go down to the dot level depending on what file type you are using.

William mentions that we generally agree on the goals.

Dan asks do we foresee having the tactile graphics bundled with the eBraille format? William says yes. And so Dan says that we then need to make sure that the graphic file needs to fit into that file type. George says yes but all the other file formats are already supported but he's not sure about PDF. Dan mentions how PDF is typically a full page and the braille file has blank space.

The meeting then concludes with an agreement to continue the discussion on the mailing list.

## Goals

1. Understand what features we would like to see in the eBraille specification when it comes to tactile graphics.
2. Recommend a minimum of two file types for inclusion in eBraille based on the highest priority features and what is technically feasible. Be informed about what authoring tools are already available and being used and use the information in our recommendation.
3. Recommend how those file types could be included in eBraille and what metadata and features should be considered for the initial eBraille specification.
4. Collect and create samples of tactile graphics in the recommended file types and, if we’re technically capable of it, include examples of the features we are recommending.

Next meeting will be on April 4th, 2023.

# 2023-2-7 Tactile Graphics Task Force Meeting

## Problem Statement Discussion
* There is a need to have labels on graphics
* Metadata would be helpful, either as part of a graphic file or the EBRF (information about a specific country on a map, etc.). This would also be useful with tactile graphics being paired with audio
* If the device doesn’t support metadata activity, it would be on the device to process that correctly
* We are likely to have students with little or no access to digital braille; metadata and interactive elements need to be able to be disabled to emboss to hard copy. This responsibility falls on the braille transcription software to ignore the nonapplicable features. We could, for example, have this show as embossing alt text or not.
* The file type will need to be created with enough care for developers to use features correctly. Alt text will need to be consistently and accurately labeled, as an example.
* References to other resources and the ability to embed tags and specific element descriptions would be best modeled in SVG file types, but we haven’t yet discussed file types.
* Specifying interactive graphics representation is important. It also needs to expand to the entirety of EBRF

## Objectives
* Tactile graphics task force could meet, make initial suggestions, then disband before reconvening as problems arise
* Recommend two graphics file types to be included in an EBRF: one being used now and an ideal for the future
* Create and collect samples that could be used for testing
* Establish methodology around creating tactile graphics: framework for how they are made, etc.
* Interactivity is featuring strongly here, both for graphics and EBRF files. We will need to figure out how interactivity works in graphics specifically and as graphics work as part of the EBRF discussion.
* Prioritize working prototype. Specifically, build onto simpler concepts as first steps
* Figure out which file types allow for levels of interactivity being discussed

## Use cases
Deadline for use cases is February 14

### Use case ideas:
* Interactive graphics
* Multiple dot heights
* Labels on graphics
* Alt text and extended descriptions
* Keys for graphics
* Distance marks
* Non-embossed media: PIAF/microcapsule paper, Cricut machines, etc.

## Action items
Discuss the following on the email list:
* Determine timeline and goals with a deadline of before the March meeting
* Continue interactivity discussion 
* What metadata should be included in the file?

# 2023-1-3 Tactile Graphics Task Force Meeting

Attendees: George Kerscher, Steve Landau, Ashley Nashleanas, Avneesh Singh, Dan Gardener, Danielle Montour, Ka, Mike Paciello, Nicole Gaines, and Susan Osterhaus
 
## Agenda
* Housekeeping:
  * Remember to say name before speaking
  * Co-chairs, Mike Paciello and Danielle Montour
* Review Problem Statement
* Use Cases
* Next meeting
 
William reads the draft problem statement and there are no major points but discussion does start on the idea of 3D models and how those might be included in the draft.
 
Two points from George, should we make a statement developing it so it works with new generation of tactile graphic devices. Even though we mention the old ones. That would eliminate 3D models, you can't emboss a 3D model. Wondering if that scope, that we're targeting those is something important to state here.
 
Danielle asks about if it's implied already that 3D models aren't included.
 
George says we might want to reference a 3D model for external printing. Here's a tactile graphic of this molecule and a reference of a 3D model.
 
Dan agrees it. One tactile graphic could have 4 or 5 different options. Having a 3D model too could be reasonable.
 
George mentions the Diagrammer project and folks should check that out. And what we have is an XML method of identifying a tactile graphic in all of its various incarnations. Whether 2D, 3D, descriptions, audio, 2 1/2D and then those graphics are produced and put in a database like ImageShare project. We need to identify what is most appropriate for
 
Ka thinks 3D models would be out of scope for the moment but could be worth thinking about it. Could be useful to display the CAD file in a viewer and all of its parts from different angles.
 
Mike mentions 3D modeling and braille and how Pearson has thought about them. Wants to acknowledge the ideas that have been brought out are useful, but thinks there is a preference for 3D models on refreshable devices in the future. Not just as 2D but maintained as 3D models.
 
Ka and Danielle thinks that this ability to view graphics from multiple angles is useful.
 
William mentions that while he doesn't want to focus too much on just the refreshable devices and wants to make sure we include embossers. Thinks embossers will continue to be useful in the future and the file type should work with them.
 
Steve Landau talks about the work he has done with Chancey Fleet and they are trying to create a more iterative tool that allows people to design their own graphics and use the SVG description tag and have the ability to emboss multiple copies iteratively and place it on a T3 tactile tablet, which is their audio tactile graphic platform. A way to use this new file type for that purpose, so that we can editing code in a text editor but with this system to very quickly iterate and throw away the intermeditate versions.
 
Steve mentions they are making an open source tool and business model is to sell devices and paper. Software is free.
 
Dan talks about how they are working on software that also does audio with tactile graphics and working with EPI on
 
ViewPlus is using SVG and they have a license key when generated on their authoring system, it's based on SVG and the new versions are open source.
 
George brings up topic of scope. Would a touch screen with a print overlay be one of the representations that we should support here.
 
William mentions that we're not as concerned with how the file is created but we do need to be aware of what features are being used and how those features are included in the file. That way we can include a means to make the most of that in our file type.
 
Dan asks about DRM. Will that be included in eBraille? William mentions that we talked very little about that in the main group but it was a weak argument for braille encoding first. Dan wonders what other publishers think about this question. Often they don't own the copyright to their own graphics.
 
George talks about his experience here and thinks we should produce content that is DRM-free, there's authoring tools, reading systems, and if somebody needs to apply protection then there's more than one way for them to do that. Bookshare and NLS are good examples of this. NLS uses strong encryption while Bookshare does fingerprinting, watermarking.
 
From the use cases, we then decide on the MVP. Don't start with the file type, start with what is needed and then we'll decide how to solve that problem.
 
William mentions putting in a use case for handling traditional image types that are already covered by xHTML and also a use case for file types that aren't covered by xHTML already (like PDF).
 
George mentions the need to make sure that folks are following through so that real work can get done in between meetings. William mentions he's been pretty lax about requiring anything from anyone since everyone is volunteering. Right now has been a slow period because of so many people being on holiday and is hoping that work will pick up as folks are coming back. Mike volunteers to review the notes and send out action items after the meeting.
 
The next meeting is scheduled for February 7th at the same time and it is agreed that we will meet again on March 7th at the same time.
 
## Action items:
* William will email notes to the group and post on GitHub. He will also send the problem statement to the email list so that folks can review it there if not on GitHub.
* Mike will review the notes and look for action items and send to list.
* George will make a use case for 3D renderings.
* Dan and Steve will work on a use case for the audio portion
* Danielle and Ka will work on a use for CAD files as it relates to 2D renderings.

# 2022-12-6 Tactile Graphics Taskforce Planning Meeting

* Andrew Flatres, Braille Product Manager, HumanWare
* Venkatesh Chari, President and CEO, Orbit Research
* Ka Li, Accessibility Analyst, NNELS
* Danielle Montour, APH Customer Service
* Leona Holloway, PHD Student in Graphics and Accessibility and Braille Transcriber
* Svetlana Vasilyeva, Lead Assistive Technology Specialist, Elita Group
* Tina Herzberg, professor and coordinator University of South Carolina Upstate
* Mike Paciello, Director, Accessibility Implementation Pearson
* Avneesh Singh, COO DAISY
* Tkáčik Michal, coordinator for Braille Authority of Slovakia
* Susan Osterhaus, statewide mathematics consultant for TSBVI, also on BANA tactile graphics committee
* George Kerscher, Chief Innovations Officer, DAISY
* Dan Gardener, CEO, ViewPlus
* William Freeman, APH Tactile Technology Product Manager

## Main overall goals for group
What files type(s) will we support?
How will we support them?

## Co-chairs

William and Mike agree to be co-chairs. After the meeting, Danielle also volunteers to co-chair with William and Mike.

## Discussion

File types have to support a certain number of features- metadata, ability to link to audio and to other documents, embossing and display on a tactile display, and other features to be determined

Mike- all of that is in the context of what file types to support.

Avneesh- two main pieces, MVP, should get MVP in one year or 1 1/2 year.
Support all various files types or can the first file type be simpler and be converted SVG? A Matrix of dots, then a low powered device can handle it in an easy way

Which are the formats that these devices can use directly?
What we are doing in this taskforce is dependent on the reading devices. We need to know what capabilities are being developed and then work to include that in our efforts.

Important to define the use cases and features that we want.

How do existing standards fit into the picture?
Avneesh recommends examining those standards. George thinks we inherit some principles from the larger ebraille group and that problem statement, talks about using existing standards. Do we need a stated goal that says we will stick to existing standards?

Tina, looking at the technology that exists and which ones will support this new file type. What kind of work must be done to work with what people already have. Also, there needs to be training.

William mentions how APH is already working on making sure people are aware of our efforts and will help with training. We'll also need to work with developers and manufacturers to ensure they are trained to implement the new file and able to communicate with their customers about it. It would be a waste if we develop a standard and no one is able to use it and/or doesn't know how to use it.

Use cases will be labeled using the tactile graphics label created in GitHub. Folks can start putting in use cases after the meeting. William offers to meet with anyone that needs training on using GitHub.

William will create a rough draft of a tactile graphics problem statement and post it on GitHub for review. It will need to be reviewed and edited by members of the taskforce and will serve as a starting point. He'll share it with co-chairs for their review before posting.

Next meeting will be 3 January at 15:00 UTC. Meeting after that will be 7 February at 15:00 UTC and then we'll schedule future meetings similarly to the main group (two at a time with option to change regular date/time and add more monthly meetings as needed)

