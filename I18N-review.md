This is a local copy of the [i18n questionnaire](https://www.w3.org/International/techniques/developing-specs?collapse) with a first set of responses. Most of the entries are fine, there are some that are irrelevant, and some of them are left empty (to be checked). Comments have been added, when necessary/possible in _italics_.

The glaring issue is of course the direction question, but that is now subject of a separate discussion.


---


## Language
### Language basics
1. [x] <a class="self" href="#lang_basics_1">​</a>It should be possible to associate a language with any piece of natural language text that will be read by a user. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_decl">more</a> 
1. [x] <a class="self" href="#lang_basics_inline">​</a>Where possible, there should  be a way to label natural language changes in inline text. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_decl">more</a>
    - _Not applicable_
1. [x] <a class="self" href="#lang_basics_meta">​</a>Consider whether it is useful to express the <a href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_meta">intended linguistic audience</a> of a resource, in addition to specifying the language used for <a href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">text processing</a>. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_decl">more</a>
    - _Not applicable_
1. [x] <a class="self" href="#tp_lang_values">​</a>A language declaration that indicates the <a href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">text processing language</a> for a range of text must associate  a single language  value with a specific range of text. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">more</a>
1. [x] <a class="self" href="#lang_attribute_xml">​</a>Use the HTML <code class="kw" translate="no">lang</code> and XML <code class="kw" translate="no">xml:lang</code> language attributes where appropriate to identify the <a href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">text processing language</a>, rather than creating a new attribute or mechanism. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_attribute_xml">more</a>
    - _Not really applicable, though the user may use `rdf:HTML` datatype with these tags_
1. [x] <a class="self" href="#metadata_lang_values">​</a>It should be possible to associate a  metadata-type language declaration (which indicates the intended use of the resource rather than the language of a specific range of text)  with multiple language  values. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_meta">more</a>
    - _This may translate into the fact of expressing language changes within one literal; this can be done using `rdf:HTML`_
1. [x] <a class="self" href="#metadata_not_lang">​</a>Attributes that express the language of external resources should not use the HTML <code class="kw" translate="no">lang</code> and XML <code class="kw" translate="no">xml:lang</code> language attributes, but should use a different attribute when they represent metadata (which indicates the intended use of the resource rather than the language of a specific range of text). <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_meta">more</a>
    - _Not applicable: JSON-LD does not add _any_ metadata to external references (i.e., URL-s)._

### Defining language values
1. [x] <a class="self" href="#lang_use_bcp47">​</a>Values for language declarations must use BCP 47. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_values">more</a>
1. [x] <a class="self" href="#lang_bcp_not_rfc">​</a>Refer to BCP 47, not to RFC 5646. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_values">more</a>
1. [x] <a class="self" href="#lang_values_valid">​</a>Be specific about what level of conformance you expect for language tags. The word "valid" has special meaning in BCP 47. Generally "well-formed" is a better choice.
1. [x] <a class="self" href="#lang_matching_bcp">​</a>Reference BCP47 for language tag matching.

### Declaring  language at the resource level
1. [x] <a class="self" href="#lang_whole_res">​</a>The specification should indicate how to define the default text-processing language for the resource as a whole. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_whole_res">more</a>
1. [x] <a class="self" href="#lang_inherit">​</a>Content within the resource should inherit the language of the text-processing declared at the resource level, unless it is specifically overridden.
1. [x] <a class="self" href="#lang_tp_meta">​</a>Consider whether it is necessary to have separate declarations to indicate the text-processing language versus metadata about the expected use of the resource. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_tp_meta">more</a>
1. [x] <a class="self" href="#lang_mixing">​</a>If there is only one language declaration for a resource, and it has more than one language tag as a value, it must be possible to identify the default text-processing language for the resource. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_tp_meta">more</a>

### Establishing the language of a content block
1. [x] <a class="self" href="#lang_block_inherit">​</a>By default, blocks of content should inherit any text-processing language set for the resource as a whole.   <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_block_inherit">more</a>
1. [x] <a class="self" href="#lang_block_change">​</a>It should be possible to indicate a change in language for blocks of content where the language changes. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_block_change">more</a>

### Establishing the language of inline runs
1. [x] <a class="self" href="#lang_inline_spans">​</a>It should be possible to indicate language for spans of inline text where the language changes. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_inline_spans">more</a>
    - _Not applicable_ 

## Text direction

_JSON-LD does not currently handle text directions due to the defficiencies of RDF. See [separate discussion](https://w3c.github.io/rdf-dir-literal/) that MAY lead to a possible solution, albeit possibly in a later version of JSON-LD only. The answers below are answered WITH THE ASSUMPTION that a separate `@direction` is introduced (now or later) alongside `@language`_

### Basic requirements
1. [x] <a class="self" href="#dir_paragraphs">​</a>It must be possible to indicate base direction for each individual paragraph-level item of natural language text that will be read by someone. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#dir_paragraphs">more</a>
1. [x] <a class="self" href="#dir_inline">​</a>It must be possible to indicate base direction changes for embedded runs of inline bidirectional text for all natural language text that will be read by someone. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#dir_inline">more</a>
   - _this is doable via the usage of `rdf:HTML`_
1. [x] <a class="self" href="#dir_inline">​</a>Annotating right-to-left text must require the minimum amount of effort for people who work natively with right-to-left scripts. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#dir_reasonable">more</a>

### Background information
1. [x] <a class="self" href="#bidi_lang">​</a>Do not assume that direction can be determined from language information. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_lang">more</a>

### Base direction values
1. [x] <a class="self" href="#bidi_values">​</a>Values for the default base direction should include left-to-right, right-to-left, and auto. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_values">more</a>
    - _It is unclear whether `auto` is meaningful in JSON-LD. But can be easily done if necessary_ 

### Handling direction in markup
1. [x] <a class="self" href="#bidi_whole_res">​</a>The spec should  indicate how to define a default base direction for the resource as a whole, ie. set the overall base direction. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_whole_res">more</a>
1. [ ] <a class="self" href="#bidi_res_default">​</a>The default base direction, in the absence of other information, should be LTR. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_res_default">more</a>
    - _can be defined alongside `@direction`, currently it isn't. However, it is not clear whether it should be done: there is a difference, in RDF, between a plain string and a `langString`, and this difference must be maintained in JSON-LD, too_
1. [x] <a class="self" href="#bidi_block_change">​</a>The content author must be able to indicate parts of the text where the base direction changes. At the block level, this should be achieved using attributes or metadata, and should not rely on Unicode control characters.
    - _This can only be done using `rdf:HTML`. JSON-LD does not provide information inside a literal_
1. [x] <a class="self" href="#bidi_block_auto">​</a>It must be possible to also set the direction for content fragments to <code class="kw" translate="no">auto</code>. This means that the base direction will be determined by examining the content itself.
    - _Not applicable_
1. [x] <a class="self" href="#bidi_block_para">​</a>If the overall base direction is set to <code class="kw" translate="no">auto</code> for plain text, the direction of content paragraphs should be determined on a paragraph by paragraph basis.
1. [x] <a class="self" href="#bidi_block_befaft">​</a>To indicate the sides of a block of text where relative to the start and end of its contained lines, you should use 'before' and 'after' (maybe block-start/block-end – the terminology is changing), rather than 'top' and 'bottom'. 
    - _Not applicable_
1. [x] <a class="self" href="#bidi_inline_start_end">​</a>To indicate the start/end of a line  you should use 'start' and 'end' rather than 'left' and 'right'. 
    - _Not applicable_
1. [x] <a class="self" href="#bidi_dedicated_attr">​</a>Provide dedicated attributes for control of base direction and bidirectional overrides; do not rely on the user applying style properties to arbitrary markup to achieve bidi control.
    - _Not applicable_


### Handling base direction for strings
1. [x] <a class="self" href="#bidi_strings_metadata">​</a>Provide metadata constructs that can be used to indicate the base direction of any natural language string. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>
1. [x] <a class="self" href="#bidi_strings_metadata">​</a>Specify that consumers of strings should use  heuristics, preferably based on the Unicode Standard first-strong algorithm, to detect the base direction of a string except where metadata is provided. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>
    - _Not applicable_
1. [x] <a class="self" href="#bidi_strings_default">​</a>Where possible, define a field to  indicate the default direction for all strings in a given resource or document. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>
1. [x] <a class="self" href="#bidi_strings_metadata_and_default">​</a>Do NOT assume that a creating a document-level default without the ability to change direction for any string is sufficient. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>
1. [x] <a class="self" href="#bidi_strings_script_tag">​</a>If metadata is not available due to legacy implementations and cannot otherwise be provided, specifications <em class="rfc2119" title="MAY">MAY<!---0.928465%--></em> allow a base direction to be interpolated from available language metadata. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>
    - _This is the current assumption, actually_
1. [x] <a class="self" href="#bidi_strings_paired_controls">​</a>Specifications <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> require the production or use of paired bidi controls. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>

### Setting base direction for inline or substring text

_For the whole section: JSON-LD does not, and should not, provide means to specify the "internals" of Literal and the way receiving applications handle Literals. (Using `rdf:HTML`, if necessary, can be used for this, but that is not a matter of JSON-LD. This makes all the points in this section not applicable._

1. [ ] <a class="self" href="#bidi_inline_change">​</a>It must be possible to indicate spans of inline text where the base direction changes. If markup is available, this is the preferred method. Otherwise your specification must require that Unicode control characters are recognized by the receiving application, and correctly implemented.
    - _JSON-LD cannot make asuumption or requirements on the receiving application; in this case it "just" transfers data._
1. [x] <a class="self" href="#bidi_inline_auto">​</a>It must be possible to also set the direction for a span to auto. This means that the base direction will be determined by examining the content itself. A typical approach here would be to set the direction based on the first strong directional character outside of any markup. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_inline_auto">more</a>
1. [x] <a class="self" href="#bidi_inline_rli">​</a>If users use Unicode bidirectional control characters, the isolating RLI/LRI/FSI with PDI characters must be supported by the application and recommended (rather than RLE/LRE with PDF) by the spec.
1. [x] <a class="self" href="#bidi_inline_rlm">​</a>Use of RLM/LRM should be appropriate, and expectations of what those controls can and cannot do should be clear in the spec. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_inline_rlm">more</a>
1. [x] <a class="self" href="#bidi_inline_dedicated_attr">​</a>For markup, provide dedicated attributes for control of base direction and bidirectional overrides; do not rely on the user applying style properties to arbitrary markup to achieve bidi control.
1. [x] <a class="self" href="#bidi_inline_all_elems">​</a>For markup, allow bidi attributes on all inline elements in markup that contain text.
1. [x] <a class="self" href="#bidi_inline_embed">​</a>For markup, provide attributes that allow the user to (a) create an embedded base direction or (b) override the bidirectional algorithm altogether; the attribute should allow the user to set the direction to LTR or RTL or the aforementioned Auto in either of these two scenarios.

## Characters


### Choosing a definition of 'character'
1. [x] <a class="self" href="#char_specific">​</a>Specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> use specific terms, when available, instead of the general term 'character'. <a href="https://www.w3.org/TR/charmod/#C067">more</a>
1. [x] <a class="self" href="#char_define">​</a>When specifications use the term 'character' the specifications <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> define which meaning they intend, and  <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> explicitly define the term 'character' to mean a Unicode code point. <a href="https://www.w3.org/TR/charmod/#C010">more</a>
1. [x] <a class="self" href="#char_physical_storage">​</a>Specifications, software and content <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> require or depend on a one-to-one relationship between characters and units of physical storage. <a href="https://www.w3.org/TR/charmod/#C009">more</a>
1. [x] <a class="self" href="#char_sounds">​</a>Specifications, software and content <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> require or depend on a one-to-one correspondence between characters and the sounds of a language. <a href="https://www.w3.org/TR/charmod/#C001">more</a>
1. [x] <a class="self" href="#char_display">​</a>Specifications, software and content <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> require or depend on a one-to-one mapping between characters and units of displayed text. <a href="https://www.w3.org/TR/charmod/#C002">more</a>
1. [x] <a class="self" href="#char_keystroke">​</a>Specifications and software <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> require nor depend on a single keystroke resulting in a single character, nor that a single character be input with a single keystroke (even with modifiers), nor that keyboards are the same all over the world. <a href="https://www.w3.org/TR/charmod/#C005">more</a>

### Defining a Reference Processing Model
1. [x] <a class="self" href="#char_single_enc">​</a>Textual data objects defined by protocol or format specifications <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be in a single character encoding. <a href="https://www.w3.org/TR/charmod/#C013">more</a>
1. [x] <a class="self" href="#char_rpm">​</a>All specifications that involve processing of text <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> specify the processing of text according to the Reference Processing Model described by the rest of the recommendations in this list. <a href="https://www.w3.org/TR/charmod/#C014">more</a>
1. [x] <a class="self" href="#char_unicode_chars">​</a>Specifications <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> define text in terms of Unicode characters, not bytes or glyphs. <a href="https://www.w3.org/TR/charmod/#C014">more</a>
1. [x] <a class="self" href="#char_transcode">​</a>For their textual data objects specifications <em class="rfc2119" title="MAY">MAY<!---0.928465%--></em> allow use of any character encoding which can be transcoded to a Unicode encoding form. <a href="https://www.w3.org/TR/charmod/#C014">more</a>
    - _not applicable: JSON itself is defined int terms of Unicode, and JSON-lD depends on that._
1. [x] <a class="self" href="#char_as_unicode">​</a>Specifications <em class="rfc2119" title="MAY">MAY<!---0.928465%--></em> choose to disallow or deprecate some character encodings and to make others mandatory. Independent of the actual character encoding, the specified behavior <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be the same as if the processing happened as follows: (a) The character encoding of any textual data object received by the application implementing the specification <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be determined and the data object <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be interpreted as a sequence of Unicode characters - this <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be equivalent to transcoding the data object to some Unicode encoding form, adjusting any character encoding label if necessary, and receiving it in that Unicode encoding form, (b) All processing <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> take place on this sequence of Unicode characters, (c) If text is output by the application, the sequence of Unicode characters <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be encoded using a character encoding chosen among those allowed by the specification. <a href="https://www.w3.org/TR/charmod/#C014">more</a>
   - _not applicable: JSON itself is defined int terms of Unicode, and JSON-lD depends on that._
1. [x] <a class="self" href="#char_different_enc">​</a>If a specification is such that multiple textual data objects are involved (such as an XML document referring to external parsed entities), it <em class="rfc2119" title="MAY">MAY<!---0.928465%--></em> choose to allow these data objects to be in different character encodings. In all cases, the Reference Processing Model <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be applied to all textual data objects. <a href="https://www.w3.org/TR/charmod/#C014">more</a>
   - _not applicable: JSON itself is defined int terms of Unicode, and JSON-lD depends on that._


### Including and excluding character ranges 
1. [x] <a class="self" href="#char_exclude">​</a>Specifications <em class="rfc2119" title="SHOULD NOT">SHOULD NOT<!---0.928465%--></em> arbitrarily exclude code points from the full range of Unicode code points from U+0000 to U+10FFFF inclusive. <a href="https://www.w3.org/TR/charmod/#C070">more</a>
1. [ ] <a class="self" href="#char_10ffff">​</a>Specifications <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> allow code points above U+10FFFF. <a href="https://www.w3.org/TR/charmod/#C077">more</a>
1. [ ] <a class="self" href="#char_internal_use">​</a>Specifications <em class="rfc2119" title="SHOULD NOT">SHOULD NOT<!---0.928465%--></em> allow the use of codepoints reserved by Unicode for internal use. <a href="https://www.w3.org/TR/charmod/#C079">more</a>
1. [x] <a class="self" href="#char_surrogate">​</a>Specifications <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> allow the use of surrogate code points. <a href="https://www.w3.org/TR/charmod/#C078">more</a>
1. [x] <a class="self" href="#char_compatibility">​</a>Specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> exclude compatibility characters in the syntactic elements (markup, delimiters, identifiers) of the formats they define. <a href="https://www.w3.org/TR/charmod/#C050">more</a>
1. [x] <a class="self" href="#char_user_defined_values">​</a>Specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> allow the full range of Unicode for user-defined values. <a href="https://www.w3.org/TR/charmod-norm/#sec_unicode_cs">more</a>

### Using the Private Use Area
1. [x] <a class="self" href="#char_not_pua">​</a>Specifications <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> require the use of private use area characters with particular assignments. <a href="https://www.w3.org/TR/charmod/#C038">more</a>
1. [x] <a class="self" href="#char_pua_mechanisms">​</a>Specifications <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> require the use of mechanisms for defining agreements of private use code points. <a href="https://www.w3.org/TR/charmod/#C039">more</a>
1. [x] <a class="self" href="#char_pua_allow">​</a>Specifications and implementations <em class="rfc2119" title="SHOULD NOT">SHOULD NOT<!---0.928465%--></em> disallow the use of private use code points by private agreement. <a href="https://www.w3.org/TR/charmod/#C040">more</a>
1. [x] <a class="self" href="#char_symbols">​</a>Specifications <em class="rfc2119" title="MAY">MAY<!---0.928465%--></em> define markup to allow the transmission of symbols not in Unicode or to identify specific variants of Unicode characters. <a href="https://www.w3.org/TR/charmod/#C041">more</a>
1. [x] <a class="self" href="#char_pictures">​</a>Specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> allow the inclusion of or reference to pictures and graphics where appropriate, to eliminate the need to (mis)use character-oriented mechanisms for pictures or graphics. <a href="https://www.w3.org/TR/charmod/#C068">more</a>
    - _this isn't a feature RDF allows, ie, JSON-LD shouldn't either. Ie, there is no "appropriate" point for this…_

### Choosing character encodings
1. [x] <a class="self" href="#char_identification">​</a>Specifications <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> either specify a unique character encoding, or provide character encoding identification mechanisms such that the encoding of text can be reliably identified. <a href="https://www.w3.org/TR/charmod/#C015">more</a>
1. [x] <a class="self" href="#char_unique_for_new">​</a>When designing a new protocol, format or API, specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> require a unique character encoding. <a href="https://www.w3.org/TR/charmod/#C016">more</a>
1. [x] <a class="self" href="#char_enc_rules">​</a>When basing a protocol, format, or API on a protocol, format, or API that already has rules for character encoding, specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> use rather than change these rules. <a href="https://www.w3.org/TR/charmod/#C017">more</a>
1. [x] <a class="self" href="#char_use_utf8">​</a>When a unique character encoding is required, the character encoding <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be UTF-8, UTF-16 or UTF-32. <a href="https://www.w3.org/TR/charmod/#C018">more</a>
1. [ ] <a class="self" href="#char_charset">​</a>Specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> avoid using the terms 'character set' and 'charset' to refer to a character encoding, except when the latter is used to refer to the MIME charset parameter or its IANA-registered values. The term 'character encoding', or in specific cases the terms 'character encoding form' or 'character encoding scheme', are <em class="rfc2119" title="RECOMMENDED">RECOMMENDED<!---0.928465%--></em>. <a href="https://www.w3.org/TR/charmod/#C020">more</a>
1. [x] <a class="self" href="#char_iana">​</a>If the unique encoding approach is not taken, specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> require the use of the IANA charset registry names, and in particular the names identified in the registry as 'MIME preferred names', to designate character encodings in protocols, data formats and APIs. <a href="https://www.w3.org/TR/charmod/#C021">more</a>
1. [x] <a class="self" href="#char_non_iana">​</a>Character encodings that are not in the IANA registry <em class="rfc2119" title="SHOULD NOT">SHOULD NOT<!---0.928465%--></em> be used, except by private agreement. <a href="https://www.w3.org/TR/charmod/#C022">more</a>
1. [x] <a class="self" href="#char_x">​</a>If an unregistered character encoding is used, the convention of using 'x-' at the beginning of the name <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be followed. <a href="https://www.w3.org/TR/charmod/#C023">more</a>
1. [x] <a class="self" href="#char_not_unique">​</a>If the unique encoding approach is not chosen, specifications <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> designate at least one of the UTF-8 and UTF-16 encoding forms of Unicode as admissible character encodings and <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> choose at least one of UTF-8 or UTF-16 as required encoding forms (encoding forms that <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be supported by implementations of the specification). <a href="https://www.w3.org/TR/charmod/#C026">more</a>
1. [x] <a class="self" href="#char_default">​</a>Specifications that require a default encoding <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> define either UTF-8 or UTF-16 as the default, or both if they define suitable means of distinguishing them. <a href="https://www.w3.org/TR/charmod/#C027">more</a>

### Identifying character encodings
1. [x] <a class="self" href="#char_heuristics">​</a>Specifications <em class="rfc2119" title="MUST NOT">MUST NOT<!---0.928465%--></em> propose the use of heuristics to determine the encoding of data. <a href="https://www.w3.org/TR/charmod/#C028">more</a>
1. [x] <a class="self" href="#char_conflict">​</a>Specifications <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> define conflict-resolution mechanisms (e.g. priorities) for cases where there is multiple or conflicting information about character encoding. <a href="https://www.w3.org/TR/charmod/#C035">more</a>

### Designing character escapes
1. [x] <a class="self" href="#char_escaping">​</a>Specifications should provide a mechanism for escaping characters, particularly those which are invisible or ambiguous. <a href="https://w3c.github.io/bp-i18n-specdev/#char_heuristics">more</a>
    - _not applicable_
1. [x] <a class="self" href="#char_esc_new">​</a>Specifications <em class="rfc2119" title="SHOULD NOT">SHOULD NOT<!---0.928465%--></em> invent a new escaping mechanism if an appropriate one already exists. <a href="https://www.w3.org/TR/charmod/#C042">more</a>
1. [ ] <a class="self" href="#char_esc_alternates">​</a>The number of different ways to escape a character <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> be minimized (ideally to one). <a href="https://www.w3.org/TR/charmod/#C043">more</a>
1. [x] <a class="self" href="#char_esc_end">​</a>Escape syntax <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> require either explicit end delimiters or a fixed number of characters in each character escape. Escape syntaxes where the end is determined by any character outside the set of characters admissible in the character escape itself <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> be avoided. <a href="https://www.w3.org/TR/charmod/#C044">more</a>
1. [x] <a class="self" href="#char_esc_hex">​</a>Whenever specifications define character escapes that allow the representation of characters using a number, the number <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> represent the Unicode code point of the character and <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> be in hexadecimal notation. <a href="https://www.w3.org/TR/charmod/#C045">more</a>
1. [x] <a class="self" href="#char_esc_acceptable">​</a>Escaped characters <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> be acceptable wherever their unescaped forms are; this does not preclude that syntax-significant characters, when escaped, lose their significance in the syntax. In particular, if a character is acceptable in identifiers and comments, then its escaped form should also be acceptable. <a href="https://www.w3.org/TR/charmod/#C046">more</a>

### Storing text
1. [x] <a class="self" href="#char_storing_logical">​</a>Protocols, data formats and APIs <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> store, interchange or process text data in logical order. <a href="https://www.w3.org/TR/charmod/#C003">more</a>
1. [x] <a class="self" href="#char_logical_storage">​</a>Independent of whether some implementation uses logical selection or visual selection, characters selected <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be kept in logical order in storage. <a href="https://www.w3.org/TR/charmod/#C075">more</a>
1. [x] <a class="self" href="#char_storing_discontiguous">​</a>Specifications of protocols and APIs that involve selection of ranges <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> provide for discontiguous logical selections, at least to the extent necessary to support implementation of visual selection on screen on top of those protocols and APIs. <a href="https://www.w3.org/TR/charmod/#C004">more</a>

### Defining 'string'
1. [x] <a class="self" href="#char_string_byte">​</a>Specifications <em class="rfc2119" title="SHOULD NOT">SHOULD NOT<!---0.928465%--></em> define a string as a 'byte string'. <a href="https://www.w3.org/TR/charmod/#C011">more</a>
1. [x] <a class="self" href="#char_string_char">​</a>The 'character string' definition <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> be used by most specifications. <a href="https://www.w3.org/TR/charmod/#C012">more</a>

### Referring to Unicode characters
1. [x] <a class="self" href="#char_ref_Uchar">​</a>Use U+XXXX syntax to represent Unicode code points in the specification. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#char_ref_Uchar">more</a>

### Referencing the Unicode Standard
1. [ ] <a class="self" href="#char_unicoderef_do">​</a>Since specifications in general need both a definition for their characters and the semantics associated with these characters, specifications <em class="rfc2119" title="SHOULD">SHOULD<!---0.928465%--></em> include a reference to the Unicode Standard, whether or not they include a reference to ISO/IEC 10646. <a href="https://www.w3.org/TR/charmod/#C062">more</a>
1. [ ] <a class="self" href="#char_unicoderef_generic">​</a>A generic reference to the Unicode Standard <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> be made if it is desired that characters allocated after a specification is published are usable with that specification. A specific reference to the Unicode Standard <em class="rfc2119" title="MAY">MAY<!---0.928465%--></em> be included to ensure that functionality depending on a particular version is available and will not change over time. <a href="https://www.w3.org/TR/charmod/#C063">more</a>
1. [ ] <a class="self" href="#char_unicoderef_latest">​</a>All generic references to the Unicode Standard <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> refer to the latest version of the Unicode Standard available at the date of publication of the containing specification. <a href="https://www.w3.org/TR/charmod/#C064">more</a>
1. [ ] <a class="self" href="#char_unicoderef_10646">​</a>All generic references to ISO/IEC 10646 <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> refer to the latest version of ISO/IEC 10646 available at the date of publication of the containing specification. <a href="https://www.w3.org/TR/charmod/#C065">more</a>

## Text-processing

_There is no text processing in JSON-LD, which makes this full section not-applicable. To make things more readable the relevant subsections have been removed from the forms_

## Resource identifiers
### Basics
1. [x] <a href="#resid_use_iris">​</a>Resource identifiers must permit the use of characters outside those of plain ASCII. <a href="https://github.com/w3c/web-annotation/issues/241">discussion</a>
1. [x] <a class="self" href="#resid_iri_conversion">​</a> Specifications <em class="rfc2119" title="MUST">MUST<!---0.928465%--></em> define when the conversion from IRI references to URI references (or subsets thereof) takes place, in accordance with Internationalized Resource Identifiers (IRIs). <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#resid_iri_conversion">more</a>
    - _Not applicable: There is no conversion defined in JSON-LD, which considers URI/IRI etc as opaque._

## Markup & syntax
### Defining elements and attributes
1. [x] <a class="self" href="#markup_attributes">​</a>Do not define attribute values that will contain user readable content. Use elements for such content.  <a href="https://www.w3.org/TR/xml-i18n-bp/#DevAttributes">more</a>
    - _Not applicable_
1. [x] <a class="self" href="#markup_attributes_fallback">​</a>If you do define attribute values containing user readable content, provide a means to indicate directional and language information for that text separately from the text contained in the element.
    - _The corresponding feature is a value in JSON-LD; see the issues around directions._
1. [ ] <a class="self" href="#markup_span">​</a>Provide a way for authors to annotate arbitrary inline content using a <code class="kw" translate="no">span</code>-like element or construct.  <a href="https://www.w3.org/TR/xml-i18n-bp/#DevSpan">more</a>
    - _For the JSON-LD case only the usage of `rdf:HTML` is appropriate. That is available._

### Defining identifiers
1. [x] <a class="self" href="#identifier_case">​</a>Identifiers should be case-sensitive.

### Working with plain text
1. [x] <a class="self" href="#plain_avoid">​</a>Avoid natural language text in elements that only allow for plain text and in attribute values.
1. [x] <a class="self" href="#plain_span">​</a>Provide a span-like element that can be used for any text content to apply information needed for internationalization. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#plain_span">more</a>
    - _For the JSON-LD case only the usage of `rdf:HTML` is appropriate. That is available._

## Typographic support
_There is no typography and rendering in JSON-LD, which makes this full section not-applicable. To make things more readable the relevant subsections have been removed from the forms_


## Local dates, times and formats
### Working with time

_JSON-LD does not have an inherent notion of date and times, except for a reference to the relevant xsd datatypes. This makes these issues not-applicable._

1. [x] <a class="self" href="#loc_time_preCE">​</a>When defining calendar and date systems, be sure to allow for dates prior to the common era, or at least define handling of dates outside the most common range.
1. [x] <a class="self" href="#loc_time_utc">​</a>When defining time or date data types, ensure that the time zone or relationship to UTC is always defined.
1. [x] <a class="self" href="#loc_time_floating">​</a>Provide a health warning for conversion of time or date data types that are "floating" to/from incremental types, referring as necessary to the <a href="https://www.w3.org/TR/timezone/"><cite>Time Zones</cite> WG Note</a>.  <a href="https://www.w3.org/TR/timezone/">more</a>
1. [x] <a class="self" href="#loc_time_leapsec">​</a>Allow for leap seconds in date and time data types.  <a href="https://w3c.github.io/bp-i18n-specdev/#loc_time_leapsec">more</a>
1. [x] <a class="self" href="#loc_time_consistency">​</a>Use consistent terminology when discussing date and time values. Use 'floating' time for time zone independent values.
1. [x] <a class="self" href="#loc_time_zone_offset">​</a>Keep separate the definition of time zone from time zone offset.
1. [x] <a class="self" href="#loc_time_zone_ids">​</a>Use IANA time zone IDs to identify time zones. Do not use offsets or LTO as a proxy for time zone.
1. [x] <a class="self" href="#loc_time_zone_field">​</a>Use a separate field to identify time zone.
1. [x] <a class="self" href="#loc_time_week">​</a>When defining rules for a "week", allow for culturally specific rules to be applied.  <a href="https://w3c.github.io/bp-i18n-specdev/#loc_time_week">more</a>
1. [x] <a class="self" href="#loc_time_week_number">​</a>When defining rules for week number of year, allow for culturally specific rules to be applied.
1. [x] <a class="self" href="#loc_time_13">​</a>When non-Gregorian calendars are permitted, note that the "month" field can go to 13 (undecimber).

### Working with personal names

_JSON-LD does not have an inherent notion of personal names, or any similar form of semantics... To make things more readable the relevant subsections have been removed from the forms_


### Designing forms
1. [x] <a class="self" href="#loc_forms_eai">​</a>When defining email field validation, allow for EAI (smtputf8) names.
    - _Not applicable_

### Working with numbers
1. [ ] <a class="self" href="#loc_numbers_shape_parse">​</a>When parsing user input of numeric values, allow for digit shaping (non-ASCII digits).
    - _Not applicable: JSON-LD does not depend on user interaction._
1. [ ] <a class="self" href="#loc_numbers_shape_display">​</a>When formatting numeric values for display, allow for culturally sensitive display, including the use of non-ASCII digits (digit shaping).
    - _Not applicable: JSON-LD does not define, or refer to, any form of display._

## Navigation
### Providing for  content negotiation based on language
1. [ ] <a class="self" href="#lang_neg">​</a>In a multilingual environment it must be possible for the user to receive text in the language they prefer. This may depend on implicit user preferences based on the user's system or browser setup, or on user settings explicitly negotiated with the user.


