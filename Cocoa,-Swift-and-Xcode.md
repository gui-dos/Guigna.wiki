# Cocoa, Swift and Xcode

## Swift

[swiftdoc.org](http://swiftdoc.org)

### The Standard Library

**IteratorProtocol**  
- associatedtype **Element**  
- **next()** -> Self.Element?

**Sequence**  
- associatedtype **Iterator**: IteratorProtocol  
- **makeIterator()** -> Self.Iterator

**Equatable**  
- **==**

**Comparable**: Equatable  
- **<**

**IndexableBase**
- associatedtype **Index**: Comparable
- var **endIndex**: Self.Index 
- var **startIndex**: Self.Index  
- **subscript**(_: Self.Index)  
- **subscript**(_: Range<Self.Index>)  
- **formIndex**(after:)  
- **index**(after:)
 
**Indexable**: IndexableBase

**Collection**: Indexable, Sequence

