# Abstract

A LaTeX cross-reference package system designed for an arbitrary set of items. 
Generates a document-order set of consecutive number labels that can be 
cross-referenced anywhere in the document. The motivating example is 
labeling chemical structures in a scientific document.

# Usage

This package solves the problem of providing a sequence of numeric labels to
represent entities in a document. The motivating example is labels for chemical
structures in a scientific document. In such a document you want the full chemical
name and a label to appear in the typeset document for each chemical structure the
first time the structure is referenced in the document text. Subsequent references
to the structure should only use the label. These labels should form a numeric
sequence, with the first chemical structure being labeled 1, the second 2 and so
on.

These labels share similar features to numeric bibliographic reference styles,
both use numbers to represent something, the numbers form a single sequence
starting from one and incrementing as references or structures appear in the 
document. Furthermore these labels or citations can appear in multiple places in the
text but must retain a single unique numeric label.

However there are a couple of differences to a bibliography. Firstly the name
of the chemical structure generally appears where it is first used in the document
along with its label rather than in a bibliography or footnote. Secondly it is
common to use a single numeric label for closely related structures, appending a
sub-label to denote individual structures, usually lower-case letters. For example
we might have “methyl acetate (**1a**)” and “ethyl acetate (**1b**)” being specific 
examples of an “acetic acid ester (**1**)” structure. Lastly, you may need to separate the
logical and actual first occurrence of a label, allowing use of labels in abstracts
and captions before a defining macro call that sets the actual number of the label
in the main document sequence.

The solution presented here uses keys to identify structures, in a similar way
to the BibTeX, with a special format that allows associating related structures to
an exemplar structure. This is achieved by using keys that contain an exclamation
mark (`main-key!sub-key`) to separate the key for an exemplar structure from a
sub-key for the related structures. Following our example above we might have
keys `acetate!methyl`, `acetate!ethyl` and `acetate` as the keys for “methyl 
acetate”, “ethyl acetate” and “acetic acid ester” respectively. Using such keys with
this package would automatically give the labels “**1a**”, “**1b**” and “**1**”. 
Alternatively in chemistry we want the sub-labels to be more meaningful, for example
denoting isomeric structures or an abbreviation for different substituents. This
package allows you to manually provide such a more meaningful sub-label for each
sub-key, for example leading to “methyl acetate (**1-Me**)” and “ethyl acetate (**1-Et**)”
and “acetic acid ester (**1**)” in the output document.

However, using sub-keys is entirely optional and you can write a complete doc-
ument without using the sub-key feature. Keys with sub-keys can be freely mixed
in a document with keys that do not have sub-keys. We suggest you generally
want to provide an exemplar key without sub-key for each set of keys which have
sub-keys. This allows you to refer in the document to the group of related 
chemicals as well as the specific structures, “acetic acid ester (**1**)” in our example above.
Hopefully the most difficult part of using the chemsec package is choosing keys for
your structures.

## Known Issues

**Note** that any labeling issue arising from this package is always resolved when the
document is processed twice in a row. It is therefore recommended that, after
making an edit, the user always processes the document twice to ensure correct
labeling.

The user should get a warning if the for some reason the labels typeset in the
document are incorrect and the document processing needs to be repeated. This
can happen when using a macro that requests the value of a label but does not set
it. These macros use current values or values set in the aux file. If the values from
the aux file need to be used they may either not be present or differ from values set
later in the document. When this happens the user should get a warning message,
however a number of issues may prevent this and it is always recommended to
process the document twice after editing to ensure the correct labeling.
Known cases of failure to get a warning message are:

* Use of macros before the document begins, for example in the abstract 
environment, may fail to issue a warning about incorrect labels. (I think this is
due to the boolean variable that signals an error being reset at the beginning
of the document.)

* Automatic sub-labels. Currently we cannot check to see if sub-labels change
during document processing. This is because sub-labels are stored as text
rather than numbers and text comparison is surprisingly difficult in LaTeX.

* User-defined sub-labels. We do not detect if a user-defined sub-label is 
defined after a request for the sub-label. This is only an issue the first time
a document is processed or when a \DefineChemical macro command is
added to the document.

# Defining structure names and sub-labels

`\DefineChemical` You define the names and optional sub-label of a compound or entity using the
`\DefineChemical { key } { name } { sub-label }` macro. This command does
not display any output in the document nor does it define the first part of the
label. This means you can define all the chemicals used in the document in a single
place rather than as they appear in the document. The list can even be placed in
a separate file included in the main file, facilitating the reuse of keys and names
in other documents. No matter where this macro is placed in the document the
`chemsec` package will use the information wherever needed.
Leaving the `{ sub-label }` argument empty for a `main!sub` key turns on 
automatic sub-labeling for this key. By default this generates sequential alphabetic
labels for each `sub` key with the same `main` key for which there is no user defined
sub-label. This means that you can manually supply labels for some `main!sub`
keys and also have `main!sub` keys without a defined label. This is advanced usage
and this package does not check to see if the automatically generated labels match
any of the user-defined labels. The name parameter can contain many LaTeX formatting 
commands, including the use of `$$` math-mode.

# ChemCite Macros

The package provides a range of macros that tailor what information about a
structure is output into the typeset document. These are the `ChemCite` family
of macros. All of these macros can have a “*” (star) suffix. This suffix indicates
this use of the macro should act as a cross-reference for the label and not as a
possible defining reference. This means that the star form can be used in abstracts,
captions and anywhere in the document you need to use a label where it might
appear before it appears in the main document text where you want the numeric
label to be defined.

## ChemCite macro

`\ChemCite{ key }` Output the label for the given key. If this is the first time the key is used and the
non-star form is used the full name precedes the label, with a star no full name is
used. For example `\ChemCite{acetate!methyl}` could give “methyl acetate (**1a**)”
the first time it appeared and “**1a**” elsewhere. The non-star form also sets the
value of the numeric label at the point it first appears in the document. The star
form uses in order; the current label if defined or a value stored in the `aux` file from
the previous time the document was processed or a dummy value. The star form
also never outputs the full name. For example `\ChemCite*{acetate!methyl}`
could give “**1a**” if it can determine the labels or output a dummy value “**0??**” (or
less likely “**0a**” or “**1??**”).

## ChemFCite Macro

`\ChemFCite{ key }` This macro always displays the structure name as well as the label for the
given key. The **F** is a mnemonic for full, indicating the full entry of the name
and label is always used. For example `\ChemFCite{acetate!methyl}` would give
“methyl acetate (**1a**)” the first time it appeared as well as elsewhere. The non-star
form also sets the value of the numeric label at the point it first appears in the
document. The star form uses in order; the current label if defined or a value
stored in the `aux` file from the previous time the document was processed or a
dummy value. For example `\ChemFCite*{acetate!methyl}` could give “methyl
acetate (**1a**)” if it can determine the labels or output a dummy value “?? (**0??**)”
or similar.

## ChemSCite

`\ChemSCite{ key }` In counterpoint to the `\ChemFCite` macro, this always only outputs the label
for the given key. The **S** is a mnemonic for short, indicating the short entry of just
the label is always used. For example `\ChemSCite{acetate!methyl}` would give
“**1a**” the first time it appeared as well as “**1a**” elsewhere. The non-star form also
sets the value of the numeric label at the point it first appears in the document.
The star form uses in order; the current label if defined or a value stored in the
aux file from the previous time the document was processed or a dummy value.
For example `\ChemSCite*{acetate!methyl}` could give “**1a**” if it can determine
the labels or output a dummy value “**0??**” (or less likely “**0a**” or “**1??**”).

## ChemMFCite

`\ChemMFCite{ key }` This macro always displays the structure name of the main part of the key
with the label for the given key. The **MF** is a mnemonic for main full or mixed
full, indicating the full entry of the main (exemplar) name is used with the label
and sub-label for the key. For example `\ChemMFCite{acetate!methyl}` would
give “acetic acid ester (**1a**)” wherever it was used. The non-star form also sets
the value of the numeric label at the point it first appears in the document. The
star form uses in order; the current label if defined or a value stored in the `aux`
file from the previous time the document was processed or a dummy value. For
example `\ChemMFCite*{acetate!methyl}` could give “acetic acid ester (**1a**)” if it
can determine the labels or output a dummy value “?? (**0??**)” or similar.

## ChemMSCite

`\ChemMSCite{ key }` This macro always displays just the label from the main part of the key. The **MS**
is a mnemonic for main short or mixed short, indicating the short entry of just the
main (exemplar) label for the key. For example `\ChemMSCite{acetate!methyl}`
would give “**1**” wherever it was used. While this macro always gives 
exactly the same result as `\ChemSCite` with just the main part of a key (e.g.
`\ChemSCite{acetate}`), it is included here because it allows the document writer
to include more context in the document as it is being written. The non-star
form also sets the value of the numeric label at the point it first appears in the
document. The star form uses in order; the current label if defined or a value
stored in the aux file from the previous time the document was processed or a
dummy value. For example `\ChemMSCite*{acetate!methyl}` could give “**1**” if it
can determine the label or output a dummy value “**0**”.

## NoCite

`\NoCite{ key }`  This macro outputs nothing in the document but sets the numeric value of the
label for the key in the document ordered sequence.

# Style macros

Style macros can be overridden by the user to control the style of the label and
accompanying text. These macros are `\ChemLabelStyle`, `\ChemFullLabelStyle`, 
`\ChemShortLabelStyle`, `\ChemMainCounterStyle` and `\ChemSubCounterStyle`. See package
documentation for more information.



























