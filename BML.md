
This page lists the available BML components and their attributes. Bold attributes are required. Attributes in italics are required to avoid NullPointerExceptions but can be empty

# Structure

BML is structured into hierarchical nodes. Each node has a type, any number of attributes and any number of child nodes.

## Nodes

A node without attributes and child nodes consists of only the type followed by a semicolon
```
type;
```
A node with attributes or child nodes consists of the type and the attributes and child nodes enclosed in curly braces. Attribute name and value are separated by the equals sign and are followed by a semicolon. The value must be enclosed in double quotation marks. The parser does not allow double quotation marks in attribute values.
```
type{attribute1="value";attribute2="value";child1;child2{attribute3="value"}}
```

# BML Components
* color: "r,g,b"
* size: "width,height"

## text
* **text**
* type: "italic", "bold", "bolditalic"
* hover

## header
* **text**

## label
* **text**
* hover

## input
* **id**
* **onenter**
* enabled: "true", "false"
* text
* maxchars

## passthrough
* **id**
* **text**

## dropdown
* **id**
* **options**: "value1,value2,value3"
* default: index of default option

## button
* **id**
* **text**
* _confirm_
* _question_
* _hover_
* default

## radio
* **id**
* **text**
* _hover_
* group
* selected
* enabled

## checkbox
* **text**
* _confirm_
* _question_
* _unconfirm_
* _unquestion_
* _hover_
* selected
* enabled

## table
* **cols**

The table is filled with children until the last complete row is reached.

##  border
Border layout. Children are added in the following order:
* North
* West
* Center
* East
* South

## scroll
* vertical: "true", "false"
* horizontal: "true", "false"

## varray
* rescale: "true", "false"

## harray
* rescale: "true", "false"

## left
Align left

## right
Align right

## center
Align center

## image
* src
* text: hover text

## tree
* **id**
* showheader
* height
* **cols**

"col" and "row" child nodes

## col (when used directly in "tree")
* **text**
* width

## row
* **id**
* **name**
* hover
* **rarity**: int
* **children**: int

"col" child nodes

## col (when used in "row")
* **id*
* **text**
* checkbox
* selected














