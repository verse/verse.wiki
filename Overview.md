# What is verse?

Verse is a protocol for keeping the state of different programs in sync. Similar to how Google docs allows multiple users to edit the same document at the same time. Only verse isn't limited to just the web. Client libraries let your C/C++, Python, and JavaSript programs talk to a verse server and share data with each other. Write your fast simulation code in C/C++ and display the results in an interactive web app!

Verse was originally created to allow you to edit 3D data with multiple different tools at the same time. This allows for faster creation of task specific programs, without having to recreate the entire 3D editing toolchain every time. Integrate your experimental animation program with your existing geometry editor, or use your favorite art program to edit textures and see the changes on your model in real time.

![](http://www.quelsolaar.com/verse/loq_and_blender.gif)

Modern verse is pretty different from the original conception as a 3D data interchange format. In the original verse you had geometry "primitives" and other relatively high level data representations, as opposed to current verse's more generic C variable types as primitives. This, along with other protocol changes, has broken compatibility with both the original verse protocol and the European Commission's [uni-verse](https://web.archive.org/web/20110718202523/http://www.uni-verse.org/) protocol. Technically this is the Verse 2.0 protocol, but since both the original verse and uni-verse are no longer maintained and are losing their web services, we feel confident in taking up the mantle.

New verse is faster then ever, and a simplified data model allows you to store and synchronize any type of data you want instead of just data types that verse explicitly supports.

## How does verse work?

Verse stores data in a tree data structure, like a file system do. A subscription system makes sure that you only use network resources for data you actually want, helping you keep your bandwidth utilization low. Data prioritization makes sure that the data that's important to you arrives quickly, but still allows you to synchronize staggering amounts of data (eventually).

The verse server keeps track of your various subscriptions and priorities, making sure you get the right data as fast as possible.

The use of low-level C variable types and UDP allows for impressive bandwidth optimization and low latencies, taking a lot of the strain out of writing netcode and keeping your user's sessions in sync.

Client libraries make managing callbacks and subscriptions easy, often using your languages built in garbage collection to manage subscriptions, unsubscribing when an instance is destroyed.

Verse also has strong user authentications, a permission system, TLS and DTLS secured connection, a WIP mongoDB storage backend, and tentative support for versioned data, making it easier to store streams of data and program lag compensation systems.

## Verse Fundamentals

### Custom Type

Every piece of data in verse has a `custom_type` integer assigned to it. This let's all the client libraries know what type of data a given node/tag/layer/etc is.

Imagine that you want to save a JPEG file to a Verse tree. You know that everyone is using "444" as the custom_type for JPEG files. So you create a class that converts a Python Image Library image into a JPEG formatted in a way that verse understands, starting with the C variable types and building more complex. You know that the custom_type is "444" so the last thing your class does is save your data into a verse node with the custom_type "444".

Your friend is writing a Javascript app that looks at all the JPEGS that get attached to a verse node. She subscribes to the node, and whenever it gets updated the verse server alerts her. She checks the node's custom_type to see if it's "444" (JPEG). If it is, she subscribes to that too.

When she subscribes to the JPEG, her client library looks at the custom_type and realizes it's a JPEG. It wraps the data in an instance of her JPEG object/instance, so that she doesn't have to deal with the JPEG as if it's just a collection of compressed pixel data. This also serves to set up callbacks, so she can run code whenever that instance if the JPEG object is modified. These callbacks are where most of the real time capabilities of verse come from.

But every piece of data has a custom_type, not just high level stuff like JPEG. Maybe the JPEG has a name, so the JPEG contains a sub node, with the custom_type "33" meaning "filename". Maybe is has EXIF data, so it contains a node with the custom_type "678", meaning "EXIF data", and that EXIF data has a Camera manufacturer (with a custom_type "22" meaning "string") and a timestamp (with a custom_type "44" meaning "time since UNIX epoch"). Of course it also includes an array of compressed pixel data (with the custom_type "445" meaning "JPEG-compressed" or maybe "446" meaning "JPEG-Progressive-compressed"), or any other data.

Of course that's just one way to use the custom_types system. Used properly, it's like you're seamlessly storing an instance of an object in the verse server.

### Node

A verse node is a container, containing any number of tag groups, layers and other nodes.

### Tag

A tag is your fundamental data type in Verse. Each tag is essentially a "value". For the sake of network performance, you're limited to making values one of several C variable types defined in the [Data Type Specification](https://github.com/verse/verse/wiki/Specification-of-Data-Types)

A tag is a "leaf node". You can't attach anything to a tag. Tags are attached-to/contained-in nodes.

### Tag Group

A tag groups lets you bundle a bunch of together. It's often used to encapsulate a bunch of data along with specific metadata. It's useful when you want a verse level "instance", an object that is mostly the same as another object (for example, a copy of a 3D file), but with custom attributes (for example, size and position). Your base 3D file could be part of more then one tag group, showing it from multiple angles or just showing multiple copies of the same data in different places.

This is more efficient then just creating a new node that points to a node or group of tags, because verse can manage subscriptions automatically.

### Layer

TODO