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

**Comparable**: Equatable

**IndexableBase**: Comparable

**Indexable**: IndexableBase

**Collection**: Indexable, Sequence


