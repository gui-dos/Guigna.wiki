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

**Collection**: Indexable, Sequence


