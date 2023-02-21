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

