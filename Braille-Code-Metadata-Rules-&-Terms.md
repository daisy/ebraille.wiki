## Rules for Braille Code Metadata
Braille code metadata terms are presented in the following form:
* Language (Required): This uses two-letter language codes (e.g., en for English, fr for French). If the language has regional distinctions, such as different braille standards in various countries, the regional code is added (e.g., en-GB for British English).
  * Refer to [Tags for Identifying Languages](https://www.rfc-editor.org/rfc/rfc5646) for more information
* Script (Optional): If the language uses more than one script, a script tag is added (e.g., Cyrl for Cyrillic, Deva for Devanagari). This ensures clarity in cases like Serbian braille, which can be written in both Latin and Cyrillic scripts.
  * Use [ISO 15924](https://unicode.org/iso15924/iso15924-codes.html) to determine how to script names.
* Braille Code (Required): This identifies the specific braille system in use, such as Unified English Braille (UEB), Nemeth for math, or Bharati for Indian languages.
  * Braille code names should be in English.
* Grade (Required): This specifies the level of contraction or complexity in the braille code, such as grade1 for uncontracted braille and grade2 for contracted braille. If the braille system does not follow a specific grading system, no-grade is used.
  * Grade names are set by how the braille code and grade is colloquially understood by its users. Allowed values are: no-grade, grade0, grade1, grade1.1, grade1.2, grade1.3, grade1.4, grade1.5, grade2, and partial.
* Specialization (Optional): For specialized systems like computer or music braille, an additional tag can be appended (e.g., comp8 for 8-dot computer braille).
  * Acceptable values are: comp8 (8-dot computer braille), comp6 (6-dot computer braille), math, music, and phonetic

## Braille code- metadata term
* Afrikaans, contracted- af Afrikaans grade2
* Afrikaans, uncontracted- af Afrikaans grade1
* Akkadian, Borger- ak Akkadian Borger grade1
* Akkadian, U.S.- ak-US Akkadian grade1
* Arabic, computer- ar Arabic no-grade comp8
* Arabic, contracted- ar Arabic grade2
* Arabic, uncontracted- ar Arabic grade1
* Armenian, computer- hy Armenian no-grade comp8
* Assamese- as Bharati grade1
* Awadhi- aw Bharati grade1
* Bashkir- ba Bashkir grade1
* Belarusian- be Belarusian grade1
* Belarusian, computer- be Belarusian no-grade comp8
* Belarusian, with capitals- be Belarusian capitals
* Bengali- bn Bharati grade1
* Bihari- bh Bharati grade1
* Braj- br Bharati grade1
* Bulgarian- bg Bulgarian grade1
* Bulgarian, computer- bg Bulgarian no-grade comp8
* Burmese, contracted- my Burmese grade2
* Burmese, uncontracted- my Burmese grade1
* Cantonese- zh Cantonese grade1
* Catalan- ca Catalan grade1
* Cherokee- chr Cherokee grade1
* Chichewa- ny Chichewa grade1
* Coptic, computer- cop Coptic no-grade comp8
* Croatian- hr Croatian grade1
* Croatian, computer- hr Croatian no-grade comp8
* Cuneiform, transliterated- cu Cuneiform Transliteration grade1
* Czech- cs Czech grade1
* Czech, computer- cs Czech no-grade comp8
* Danish, computer, 1993- da Danish 1993 no-grade comp8
* Danish, computer, 2022- da Danish 2022 no-grade comp8
* Danish, contracted, 6 dot, 1993- da Danish 1993 6dot grade2
* Danish, contracted, 6 dot, 2022- da Danish 8dot 2022 grade2
* Danish, contracted, 8 dot, 1993- da Danish 1993 8dot grade2
* Danish, contracted, 8 dot, 2022- da Danish 8dot 2022 grade2
* Danish, partially contracted, 6 dot, 1993- da Danish 1993 6dot partial
* Danish, partially contracted, 8 dot, 1993- da Danish 1993 8dot partial
* Danish, uncontracted, 6 dot, 1993- da Danish 1993 6dot grade1
* Danish, uncontracted, 6 dot, 2022- da Danish 6dot 2022 grade1
* Danish, uncontracted, 8 dot, 1993- da Danish 1993 8dot grade1
* Danish, uncontracted, 8 dot, 2022- da Danish 8dot 2022 grade1
* Dravidian, computer- dr Dravidian no-grade comp8
* Dutch- nl Dutch grade1
* Dutch, computer- nl Dutch no-grade comp8
* English, Canada, computer- en-CA CBC no-grade comp8
* English, U.K., computer- en-GB SEB no-grade comp8
* English, U.K., contracted- en-GB SEB grade2
* English, U.K., uncontracted- en-GB SEB grade1
* English, U.S., computer, 6 dot- en-US CBC 6dot no-grade comp6
* English, U.S., computer, 8 dot- en-US CBC 8dot no-grade comp8
* English, U.S., computer, NABCC- en-US NABCC no-grade comp8
* English, U.S., contracted- en-US EBAE grade2
* English, U.S., uncontracted- en-US EBAE grade1
* English, unified, contracted- en ueb grade2
* English, unified, uncontracted- en ueb grade1
* Esperanto- eo Esperanto grade1
* Esperanto x system- eo x system
* Estonian, computer- et Estonian no-grade comp8
* Ethiopic- gez Ethiopic grade1
* Filipino, contracted- fil Filipino grade2
* Finnish- fi Finnish grade1
* Finnish, computer- fi Finnish no-grade comp8
* French, computer- fr French no-grade comp8
* French, contracted- fr French grade2
* French, uncontracted- fr French grade1
* Georgian- ka Georgian grade1
* German, computer, 6 dot- de German 6dot no-grade comp6
* German, computer, 8 dot- de German 8dot no-grade comp8
* German, contracted- de German grade2
* German, contracted, with capitals- de German capitals grade2
* German, partially contracted- de German partial grade1
* German, partially contracted, with capitals- de German partial capitals grade1
* German, uncontracted- de German grade0
* German, uncontracted, with capitals- de German capitals grade0
* Gondi- gon Gondi grade1
* Greek- el Greek grade1
* Greek, international, English, composed- el international EN composed
* Greek, international, English, decomposed- el international EN decomposed
* Greek, international, Spanish- el international ES grade1
* Gujarati- gu Bharati grade1
* Hawaiian- haw Hawaiian grade1
* Hebrew, Biblical- hbo Hebrew Biblical grade1
* Hebrew, modern- he Hebrew grade1
* Hebrew, modern, computer- he Hebrew no-grade comp8
* Hindi- hi Bharati grade1
* Hungarian, computer- hu Hungarian no-grade comp8
* Hungarian, contracted- hu Hungarian grade2
* Hungarian, partially contracted- hu Hungarian partial
* Icelandic- is Icelandic grade1
* International Phonetic Alphabet 2005- mul IPA Braille 2005, no-grade phonetic
* Inuktitut- iu Inuktitut grade1
* Irish, contracted- ga Irish grade2
* Irish, uncontracted- ga Irish grade1
* isiXhosa, contracted- xh isiXhosa grade2
* isiXhosa, uncontracted- xh isiXhosa grade1
* isiZulu, contracted- zu isiZulu grade2
* isiZulu, uncontracted- zu isiZulu grade1
* Italian- it Italian grade1
* Italian, computer- it Italian no-grade comp8
* Japanese, Kantenji- ja Kantenji grade0
* Japanese, Kantenji- ja Kantenji UCS2 grade0
* Kannada- kn Bharati grade1
* Kazakh- kk Kazakh grade1
* Khasi- kha Khasi grade1
* Khmer- km Khmer grade1
* Kinyarwanda- rw Kinyarwanda grade1
* Konkani- kok Bharati grade1
* Korean, contracted- ko Korean grade2
* Korean, contracted, 2006- ko Korean 2006 grade2
* Korean, uncontracted- ko Korean grade1
* Korean, uncontracted, 2006- ko Korean 2006 grade1
* Kurdish- ku Kurdish grade1
* Kurukh- kru Bharati grade1
* Lao- lo Lao grade1
* Latvian- lv Latvian grade1
* Lithuanian, 6 dot- lt Lithuanian grade1
* Lithuanian, 8 dot- lt Lithuanian grade1
* Luganda- lg Luganda grade1
* Malay- ms Malay grade1
* Malayalam- ml Bharati grade1
* Maltese, computer- mt Maltese no-grade comp8
* Mandarin, mainland China, common braille scheme- zh-CN Mandarin common grade1
* Mandarin, mainland China, double phonic- zh-CN Mandarin double-phonic grade2
* Mandarin, mainland China, with tones- zh-CN Mandarin with-tones grade1
* Mandarin, mainland China, without tones- zh Hans Mainland grade1 noTones
* Mandarin, Taiwan, bopomofo- zh-TW Bopomofo grade1
* Manipuri- mni Manipuri grade1
* Maori- mi Maori grade1
* Marathi- mr Bharati grade1
* Marwari- mwr Marwari grade1
* Mongolian, contracted- mn Mongolian grade2
* Mongolian, uncontracted- mn Mongolian grade1
* Munda- mun Munda grade1
* Music- zxx Braille Music no-grade music
* Nemeth- zxx Nemeth no-grade math
* Nepali- ne Bharati grade1
* Northern Kurdish- kmr Kurdish grade1
* Norwegian, computer- no Norwegian no-grade comp8
* Norwegian, contracted, grade 1- no Norwegian grade1
* Norwegian, contracted, grade 2- no Norwegian grade2
* Norwegian, contracted, grade 3- no Norwegian grade3
* Norwegian, uncontracted, 6 dot- no Norwegian 6dot grade1
* Norwegian, uncontracted, 8 dot- no Norwegian 8dot grade1
* Norwegian, uncontracted, 8 dot, 6 dot fallback- no Norwegian 8dot- 6dot-fallback grade1
* Oriya- or Bharati grade1
* Pali- pi Pali grade1
* Persian- fa Persian grade1
* Persian, computer- fa Persian no-grade comp8
* Polish- pl Polish grade1
* Polish, computer- pl Polish no-grade comp8
* Portuguese, computer- pt-PT Portuguese no-grade comp8
* Portuguese, contracted- pt-PT Portuguese grade2
* Portuguese, uncontracted- pt-PT Portuguese grade1
* Punjabi- pa Bharati grade1
* Romanian, computer- ro Romanian no-grade comp8
* Romanian, uncontracted- ro Romanian grade1
* Russian- ru Russian grade1
* Russian, computer- ru Russian no-grade comp8
* Russian, contracted- ru Russian grade2
* Russian, for program sources- ru Russian program grade0
* Russian, with capitals- ru Russian capitals grade1
* Sanskrit- sa Bharati grade1
* Scottish Gaelic, computer- gd Gaelic no-grade comp8
* Sepedi, contracted- nso Sepedi grade2
* Sepedi, uncontracted- nso Sepedi grade1
* Serbian- sr Serbian grade1
* Serbian, Cyrillic- sr Serbian grade1 Cyrl
* Sesotho, contracted- st Sesotho grade2
* Sesotho, uncontracted- st Sesotho grade1
* Setswana, contracted- tn Setswana grade2
* Setswana, uncontracted- tn Setswana grade1
* Sindhi- sd Bharati grade1
* Slovak- sk Slovak grade1
* Slovenian- sl Slovenian grade1
* Slovenian, computer- sl Slovenian no-grade comp8
* Spanish, computer- es Spanish no-grade comp8
* Spanish, contracted- es Spanish grade2
* Spanish, uncontracted- es Spanish grade1
* Swahili, contracted, grade 1.2- sw Swahili grade1.2
* Swahili, contracted, grade 1.3- sw Swahili grade1.3
* Swahili, contracted, grade 1.4- sw Swahili grade1.4
* Swahili, contracted, grade 1.5- sw Swahili grade1.5
* Swahili, contracted, grade 2- sw Swahili grade2
* Swahili, uncontracted- sw Swahili grade1
* Swedish, computer, 1989- sv Swedish 1989 no-grade comp8
* Swedish, computer, 1996- sv Swedish 1996 no-grade comp8
* Swedish, contracted- sv Swedish grade2
* Swedish, partially contracted- sv Swedish grade1
* Swedish, uncontracted- sv Swedish grade0
* Syriac- syr Syriac grade1
* Tamil- ta Bharati grade1
* Tamil, computer- ta Bharati no-grade comp8
* Tatar- tt Tatar grade1
* Telugu- te Bharati grade1
* Thai, computer- th Thai no-grade comp8
* Thai, partially contracted- th Thai partial
* Thai, uncontracted- th Thai grade1
* Tibetan, computer- bo Tibetan no-grade comp8
* Tshivenda, contracted- ve Tshivenda grade2
* Tshivenda, uncontracted- ve Tshivenda grade1
* Turkish, computer- tr Turkish no-grade comp8
* Turkish, contracted- tr Turkish grade2
* Turkish, uncontracted- tr Turkish grade1
* Ugaritic- uga Ugaritic grade1
* Ukrainian- uk Ukrainian grade1
* Ukrainian, computer- uk Ukrainian no-grade comp8
* Ukrainian, with capitals- uk Ukrainian capitals grade 1
* Urdu, contracted- ur Urdu grade2
* Urdu, uncontracted- ur Urdu grade1
* Uzbek- uz Uzbek grade1
* Vietnamese, computer- vi Vietnamese no-grade comp8
* Vietnamese, contracted- vi Vietnamese grade2
* Vietnamese, partially contracted- vi Vietnamese grade1
* Vietnamese, Saigon, contracted- vi Vietnamese Saigon grade2
* Vietnamese, uncontracted- vi Vietnamese grade0
* Welsh, contracted- cy Welsh grade2
* Welsh, uncontracted- cy Welsh grade1
* Yakut- sah Yakut grade1
* Yiddish- yi Yiddish grade1