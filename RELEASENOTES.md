## 0.21.0





feature: add -mulleData for reading URL data through scheme handlers

* new `-mulleData` method on NSURL returns an NSData by dispatching to the registered scheme handler's optional `openURL` selector
* `MulleURLSchemeHandler` gains an optional `openURL` selector for supplying data
* `NSData(NSURL)` reads now route through `-mulleData`, so any scheme with a registered `openURL` handler is supported, not just `file:`



* Fix the mulle-sde homepage links in README to point to https://mulle-sde.github.io/


feature: add scheme handler support for reading URL data

* new `-mulleData` method dispatches to the registered scheme handler's `openURL` selector
* `MulleURLSchemeHandler` gains an optional `openURL` selector for loading data
* `+dataWithContentsOfURL:` and `-initWithContentsOfURL:` now load data from any registered scheme instead of file URLs only
* **BREAKING**: the ``mulle_strnstr`` declaration was removed from `NSURL.h`


## 0.20.0







* Document NSURL file URL support methods (-fileSystemRepresentation, -getFileSystemRepresentation:maxLength:, +fileURLWithPath:, +fileURLWithPath:isDirectory:, +fileURLWithPathComponents:)
* Document the NSData(NSURL) category for reading and writing data via URLs
* Document the NSURLFileScheme global and correct the dependency name to MulleFoundation



* Document NSURL file URL support methods (-fileSystemRepresentation, -getFileSystemRepresentation:maxLength:, +fileURLWithPath:, +fileURLWithPath:isDirectory:, +fileURLWithPathComponents:)
* Document the NSData(NSURL) category for reading and writing data via URLs
* Document the NSURLFileScheme global and correct the dependency name to MulleFoundation


feature: add file URL support and NSData URL category

* NSURL gains file: scheme support with `+fileURLWithPath:`, `+fileURLWithPath:isDirectory:`, `+fileURLWithPathComponents:`, `-fileSystemRepresentation` and `-getFileSystemRepresentation:maxLength:`, plus the `NSURLFileScheme` global
* new `NSData(NSURL)` category adds `+dataWithContentsOfURL:`, `+dataWithContentsOfURL:options:error:`, `-initWithContentsOfURL:` and `-writeToURL:atomically:`
* `NSHost` gains `+currentHost`


### 0.19.2

Various small improvements

### 0.19.1


feature: NSHost conforms to MulleObjCFuture protocol

* NSHost now declares conformance to the MulleObjCFuture protocol
