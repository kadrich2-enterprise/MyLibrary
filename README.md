# MyLibrary

A Swift package.

## Installation

Add MyLibrary to the `dependencies` in your `Package.swift`:

```swift
.package(url: "https://github.com/sierravince04-design/MyLibrary.git", from: "0.1.0")
```

Then add `"MyLibrary"` to the dependencies of the target that uses it.

In Xcode, choose **File > Add Package Dependencies…** and enter the repository's URL.

## Usage

```swift
import MyLibrary

hello() // prints "Hello, world!"
```

## Requirements

Swift 6.4 or later.
