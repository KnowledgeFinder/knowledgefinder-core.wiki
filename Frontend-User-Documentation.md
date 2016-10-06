[[full-text-search]]
== Full text search
[<<simple-search, Simple search>>] [<<matched-phrase-search, Matched phrase search>>]
[<<disjunctive-search, Disjunctive search>>] [<<conjunctive-search, Conjunctive search>>] [<<exclusive-search, Exclusive search>>] [<<wildcard-searches, Wildcard searches>>] [<<fuzzy-search, Fuzzy search>>]

:imagesdir: https://github.com/DLR-SC/wiki-attachments/blob/master/KnowledgeFinder

image:search.png[search bar]

The full-text field searchs the given value in title, description, authors and keywords of the documents.

=== Simple search
[[simple-search]]
By default it search for content that contains any of the given values.

*Example*

This search look for documents with 'germany' or  '2002'
----
germany 2002
----

[[matched-phrase-search]]
=== Matched phrase search
Use double quotes to search for content that contains exactly a phrase.

*Example*

This search look for documents that contain exactly 'germany 2002'
----
"germany 2002"
----

[[disjunctive-search]]
=== Disjunctive search
Use OR operador to search for content that contains one of the given terms.

*Example*

To search for content that contains 'germany' or '2002', use the operator OR in capital letters.
germany OR 2002
----
germany OR 2002
----

[[conjunctive-search]]
=== Conjunctive search
Use AND operador to search for content that contains all given  terms.

*Example*

To search for content that contains 'germany' and '2002', use the operator AND in capital letters.
----
germany AND 2002
----

[[exclusive-search]]
=== Exclusive search
Use - or NOT to exclude documents that contains a value.

*Example*

To search for content that contains 'germany' but NOT '2002', use the operator - or NOT in capital letters.
----
germany NOT 2002
germany -2002
----

[[wildcard-searches]]
=== Wildcard searches

Use wirdcards ? (one character) and  *(multiple characters) to substitute a character as a stand in for any word or letter in a search phrase.

*Examples*

To search for '2030' or '2010' you can use a question mark as a wildcard:
---- 
20?0 
----
To search for 'german' or 'germany' you can use an asterisk as a wildcard:
----
german*
----

You can use wildcards anywhere within a word, even at the very beginning:
----
*rmany
----

You can also combine search characters to get the exact word. For example the search term below will return 'germany' but not 'german':
----
ge*man?
----

=== Fuzzy search
[[fuzzy-search]]
Use a tilde character to find words spelled similarly.

To search for traffic, if unsure about spelling:
----
trafic~
----

[[navigation]]
== Navigation
[<<actions, Actions>>] [<<interactions, Interactions>>]

image:menu.png[]

The navigation menu shows all the properties in groups. For each menu item it is shown the number of documents with this property for the current selection. If it is 0, this item is deactivate".

[[actions]]
=== Actions
*Select and deselect an item*

When you click in a text of one item, it will used for filtering the documents. By clicking in  you deselected it for searching.

*"Hide in Graph" and "Show in Graph"*

By clicking the buttons "Hide in Graph" and "Show in Graph" you can select which subelements of the main items will be removed or added for the Data Exploration.

*"Show Group" and "Hide Group"*

By clicking the buttons "Show Group" and "Hide Group" you can select which sublements of a group will be removed or added for the Data Exploration.

[[interactions]]
=== Interactions

*Mouse over an item*

If you move the mouse pointer over an active item, this node and all its related nodes will be highlighted in the Data Exploration. In the Results list, all the documents with this attribute will be highlighted.

An Information message is shown with the properties of this element.

== Data Exploration
[<<nodes, Nodes>>] [<<edges, Edges>>]

image:graph1.png[]

The Data Exploration Graph represents the metadata of the current documents and the relations between them.

=== Nodes

Each node represents a mentadata. Its size and the number of documents with this metadata are directly proportional.

*Select an item*

When you click in one item, it will used for filtering the documents. By clicking in image::x.png[] on the <<navigation, Navigation>> or <<current_selection, Current selection>> you remove it from the query string.

*Mouse over*

If the mouse is over one node, all the nodes without a directly relation with it will be lowlighted. In the <<results, Results>> list, all the documents with this attribute will be highlighted. In the <<navigation, Navigation>>, this attribute is also highlighted.

An Information message is shown with the properties of this element.

=== Edges

Each edge represents a relation between two mentadatas. Its width is directly proportional with the numbers of documents that have both attributes and its length is inversely proportional.

*Select an edge*

When you click in one edge, its both nodes will used for filtering the current documents.

*Mouse over*

If the mouse is over one edge, all the nodes without a directly relation with its extremes will be lowlighted. In the <<results, Results>> list, all the documents with both attributes will be highlighted.
In the <<navigation, Navigation>>, these attributes are also highlighted.

An Information message is shown with the properties of this edge.

[[results]]
== Results
[<<sorting, Sorting>>] [<<results-counter, Results counter>>] [<<more-information, More information>>] [<<text-highlighting, Text highlighting>>] [<<interactions, Interactions>>]

image::results.png[]

[[sorting]]
=== Sorting
By selecting one of the options of the field "Sort by" you can select how to sort the results list of the current documents.

- A-Z Title: list in alphabetical order
- Z-A Title: list in reverse alphabetical order
- Relevante: from highest score to lowest score
- Actuality: Modified Date Newest to Oldest

[[results-counter]]
=== Results counter
When the list of documents changes, the counter is updated.

[[more-information]]
=== More information
For each document there is a link "More information" to open a popup window with all its available information.

[[text-highlighting]]
=== Text highlighting
If a <<full-text-search, Full-Text search>> is activated, these strings in all the titles and descriptions are highlighted.

image::popup.png[]
image::highresult.png[]

[[interactions]]
=== Interactions
*Mouse over*

When the mouse moves over a document, all the nodes without a directly relation with document will be lowlighted. In the <<navigation, Navigation>>, all its attributes are also highlighted.

[[current-selection]]
== Current selection

image::current.png[]

In the current selection the user can deactivate all the current filters and searched strings. By clicking element it will removed from the query string.