## Introduction
This document derives the technical requirements from the use cases submitted to the ebraille repository and analyzes which existing standards can meet the technical requirements. The objective of this analysis is to provide recommendations for deciding the direction of the project from here on.

## Analysis

###  Requirements for a standalone content document
1.	Reflowable text: Cannot be addressed by existing braille formats like PEF and BRF. HTML and DAISY XML (DTBook.xml) support it.

2.	Braille text and graphics in the same content document: Cannot be addressed by existing braille formats like PEF and BRF. HTML and DAISY XML 
(DTBook.xml) support graphics and text in the same document.
3.	Enable navigation to structural elements within the document (move to next heading, next paragraph etc.): Cannot be addressed by existing braille 
formats like PEF and BRF, though PEF can be extended to have links.  HTML and DAISY XML (DTBook.xml) support it.
4.	Enable special operations like showing/hiding some text, emphasizing or suppressing some text etc.: Cannot be addressed by existing braille 
formats like PEF and BRF. HTML and DAISY XML (DTBook.xml) provide mark-up, which can help to achieve it to an extent.
5.	Enable the use of alt-text and extended descriptions: Cannot be addressed by existing braille formats like PEF and BRF. HTML and DAISY XML 
(DTBook.xml) support it.
6.	Make available electronic reading material in transcribed braille characters instead of displaying the text characters converted on the fly into 
braille characters: Supported by existing braille formats like PEF, BRF etc. Also Supported by HTML, DAISY XML (DTBook.xml).
7.	Enable braille reading system to switch to another code: Cannot be addressed by existing braille formats like PEF and BRF. EPUB 3.0 and 3.0.1 
(earlier versions) supported switching.
8.	Enable dynamic arrangement of the spatial material instead of using a fixed layout: Cannot be addressed by existing braille formats like PEF and 
BRF. For HTML and EPUB, we should explore if this can be done through CSS or by extending CSS.
9.	Standardize the encoding for braille characters used across the world: Irrespective of the file format this more of political challenge to 
achieve consensus on braille encoding. We will need the backing of braille authorities to achieve it.

#### Related use cases
* Navigation through document structural elements: https://github.com/daisy/ebraille/issues/1
* Seamlessly use the braille files produced in different parts of the world: https://github.com/daisy/ebraille/issues/2
* Graphics and braille should be in same file/document: https://github.com/daisy/ebraille/issues/3
* Reflowing of the text: https://github.com/daisy/ebraille/issues/4
* Consistent encoding: https://github.com/daisy/ebraille/issues/6
* Reformat tables from spatial to linear: https://github.com/daisy/ebraille/issues/8
* Navigation inside the publication via hyperlink: https://github.com/daisy/ebraille/issues/9
* Hide text based on the user's preferences: https://github.com/daisy/ebraille/issues/10
* Abbreviated Table Headers: https://github.com/daisy/ebraille/issues/23
* Text Descriptions of Tactile Graphics: https://github.com/daisy/ebraille/issues/24
* Designating Braille Math Code: https://github.com/daisy/ebraille/issues/25
* Include semantic markup for multiple purposes: https://github.com/daisy/ebraille/issues/28
* Need markup that can account for spatial materials: https://github.com/daisy/ebraille/issues/30

### Requirements for set of content documents weaved into a publication

10.	Enable logical reading order of the content documents: PEF is a single XML file, therefore logical reading order comes with it. BRF does not have the concept of binding multiple files in logical reading order. DAISY, EPUB and Web Publications provide this functionality.

11.	Enable navigation across the structural elements of multiple content documents (go to a section, a page etc.): Cannot be addressed by BRF. DAISY and EPUB supports it. PEF is a single XML file, which can be extended to use links for internal navigation.

#### Related use cases:
* Navigation inside the publication via hyperlink: https://github.com/daisy/ebraille/issues/9
* Support multiple files in a publication for optimizing use of resources: https://github.com/daisy/ebraille/issues/11

### Metadata

12.	Publication metadata for the users/readers: Doublin core metadata addresses this requirement to a very good extent.

13.	Accessibility metadata for the users/readers: Accessibility metadata in schema.org and ONIX addresses this requirement to a good extent.

14.	Braille metadata for the users/readers: We would need to add the missing pieces and build consensus on it.

15.	Braille metadata for reading systems: We would need to add the missing pieces and build consensus on it.

#### Related use cases:
* Include Braille Grade in Metadata: https://github.com/daisy/ebraille/issues/19
* Include Braille Code in Metadata: https://github.com/daisy/ebraille/issues/20
* Include Producer Name in Metadata: https://github.com/daisy/ebraille/issues/21
* Include Page Layout Information in Metadata: https://github.com/daisy/ebraille/issues/22
* Designating Braille Math Code: https://github.com/daisy/ebraille/issues/25
* Include general information about document in metadata: https://github.com/daisy/ebraille/issues/27

### Identify or develop specifications for displaying graphics
16.	There are many formats for showing images and graphics for example PNG, JPG, SVG etc., we need to figure out if the requirements of multiple line braille displays can be fulfilled by some of the existing formats or if we need to start work on a new format for displaying graphics through braille dots.

#### Related use cases:
* Dynamic tactile graphics for use in digital source files: https://github.com/daisy/ebraille/issues/13

### Packaging

17.	Enable packaging of multiple files of braille publication. This should be an additional specification to ensure that unpackaged ebraille and packaged ebraille are both valid. The packaging requirement can be addressed by using EPUB 3 container, Light Weight packaging format, zip etc.

#### Related use case:
* Ability to package the files of the braille publication: https://github.com/daisy/ebraille/issues/33

### Additional design considerations
18.	Support multiple versions of the same content inside the publication. For example, one set of files can be of contracted braille and another version of the same content in uncontracted braille, or one set of files can be in braille and other version of files of the same content in print text: The earlier versions of EPUB 3 supported it, but it was removed from EPUB 3.3 due to lack of adoption in the publishing industry. 

19.	Ability to switch from one version to another version of the content file without losing the reading position.

20.	Ability to read reflowable braille as well as emboss the braille from the same braille publication. It is worth mentioning that in the principles which we established for this project, we prioritized supporting reflowable braille in case we end up with competing priorities.

#### Related use cases:
* Synchronized switching between braille display and TTS audio: https://github.com/daisy/ebraille/issues/7
* Control over Contracted - Uncontracted braille: https://github.com/daisy/ebraille/issues/18
* Use the same file set for embossing and dynamic content: https://github.com/daisy/ebraille/issues/31

## Conclusion and recommendations
The analysis of the technical requirements derived from the use cases makes it clear that the existing braille formats like PEF, BRF etc. do not support most of the technical requirements for the content. It is possible to extend the existing braille formats for this purpose, but it would require significant amount of work. On the other hand, the digital text publishing formats like HTML, DAISY XML (DTBook.xml) are much closer to meeting all the technical requirements for the content. Therefore, extending digital publishing formats like HTML, DAISY XML etc. is the recommended approach.

The next question is: which one of the digital publishing formats should be our first preference?

HTML/XHTML and CSS are very widely used on the web as well as in publications. It will help in quick adoption and integration with the main stream technologies, many engineers around the world know these specifications well and software and libraries for processing HTML and CSS are widely available. On the other hand, extending these specifications according to our needs is very challenging. HTML is maintained by [WHATWG](https://whatwg.org/), which is driven by the browsers and adding the features which do not have the web as the primary use case is an uphill battle. CSS is maintained by W3C and we would face similar challenges in extending it. We do have a work around for this problem, DAISY Consortium can create a customized version of HTML or CSS and add the new features in a way which allows web browsers to ignore these additional features and render it as a web page, while the specialized reading systems can make the use of these additional features.

DAISY XML (DTBook.xml) is well known in the DAISY community, it is owned by DAISY Consortium so extending it is comparatively straight forward, it is not a mainstream specification but engineers in DAISY community know it quite well and many people in DAISY community have created software and libraries for processing it. On the other hand, its scope is limited to DAISY Community and it would be challenging if we plan to integrate it with the main stream technologies some time in future. 

Therefore, we recommend leveraging HTML/XHTML and CSS for this work and keep DAISY XML (DTBook.xml) as a back-up. In case we hit a blockage in extending HTML/XHTML and CSS specifications according to our needs, then we can fall back on extending DAISY XML.

For weaving HTML/HTML content documents together into a publications, we can leverage any of the existing mechanism’s like [EPUB 3](https://www.w3.org/TR/epub-33/), [Web publications](https://www.w3.org/TR/wpub/), HTML index file etc.

Metadata:

Metadata for the braille publication is another essential component of our work. We recommend leveraging the Dublin Core for publication metadata and schema.org for accessibility metadata. We will need to work on the braille specific metadata, some of which is for the use of the readers, and some of it is for giving instructions or information to the reading systems.

Packaging specification:

We need to provide an option to package the file set of the braille publication. We can leverage any of the following existing specifications:
* Open Container Format (used by EPUB 3): https://www.w3.org/TR/epub-33/#sec-ocf
* light Weight Packaging Format: https://www.w3.org/TR/lpf/#:~:text=Lightweight%20Packaging%20Format%20(or%20LPF,that%20comprise%20a%20digital%20publication%20
* Zip or a variant 
* WICG Web Packaging Format would be also available some time in the future https://github.com/WICG/webpackage

Braille graphics specifications:

We need to figure out if the requirements of multiple line braille displays can be fulfilled by some of the existing image formats or if we need to start work on a new format for displaying graphics through braille dots. This is a vast topic and needs more research. This may be delegated to a dedicated task force which works in close collaboration with the reading systems or reading device developers and provide the recommendations.


