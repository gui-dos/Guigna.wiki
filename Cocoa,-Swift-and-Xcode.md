# Cocoa, Swift and Xcode

## Swift

[swiftdoc.org](http://swiftdoc.org)

### The Standard Library

**IteratorProtocol**  
associatedtype **Element**  
**next()** -> Self.Element?

**Sequence**  
associatedtype **Iterator**: IteratorProtocol  
**makeIterator()** -> Self.Iterator

**Equatable**  
**==**

**Comparable**: Equatable  
**<**

**IndexableBase**  
associatedtype **Index**: Comparable  
var **endIndex**: Self.Index  
var **startIndex**: Self.Index  
**subscript**(\_: Self.Index)  
**subscript**(\_: Range\<Self.Index\>)  
**formIndex**(after:)  
**index**(after:)
 
**Indexable**: IndexableBase  
associatedtype **IndexDistance**: SignedInteger = Int  
**distance**(from:to:)  
**formIndex**(\_:offsetBy:)  
**formIndex**(\_:offsetBy:limitedBy:)  
**index**(\_:offsetBy:)  
**index**(\_:offsetBy:limitedBy:)

**Collection**: Indexable, Sequence  
associatedtype **Indices**: IndexableBase, Sequence = DefaultIndices\<Self\>  
var **count**: Self.IndexDistance  
var **first**: Self.Iterator.Element?  
var **indices**: Self.Indices  
var **isEmpty**: Bool  
**prefix**(through:)  
**prefix**(upTo:)  
**suffix**(from:)

### Command Line Tools

#### xcrun

#### xcode-select

#### xcodebuild