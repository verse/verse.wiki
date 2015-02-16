#What is verse?

Verse is a protocol for keeping the state of different programs in sync. Similar to how google docs allows multiple users to edit the same document at the same time. Only verse isn't limited to just the web. Client libraries lets your C/C++, Python, and JavaSript programs talk to a verse server and share data with eachother. Write your fast simulation code in C++ and display the results in an interactive web app!

Verse was originally created to allow you to edit 3D data with multiple different tools at the same time. This allows for faster creation of task specific programs, without having to recreate the entire 3D editing toolchain every time. Integrate your experemental animation program with your existing geometry editor, or use your favorite art program to edit textures and see the changes on your model in real time.

![](http://www.quelsolaar.com/verse/loq_and_blender.gif)

Modern verse is pretty different from the original conception as a 3D data interchange format. In the original verse you had geometry "primtitives" and other relativly high level data representations, as opposed to current verse's more generic C variable types as primitives. This, allong with other protocol changes, has broken compatibility with both the original verse protocol and the European Commission's [uni-verse](https://web.archive.org/web/20110718202523/http://www.uni-verse.org/) protocol. Technically this is the verse2 protocol, but since both the original verse and uni-verse are no longer maintained and are losing their web service, we feel confident in taking up the mantle.

New verse is faster then ever, and a simiplified datamodel allows you to store and synchronize any type of data you want instead of just data types that verse explicitly supports.

#How does verse work?

Verse stores data in a tree data structure, like a file system or the HTML in your web browser. A subscription system makes sure that you only use network resources for data you actually want, helping you keep your bandwidth usage low. Data prioritization makes sure that the data that's important to you arrives quickly, but still allows you to synchronize staggering ammounts of data (eventually).

The verse server keeps track of your various subscriptions and priorities, making sure you get the right data as fast as possible.

The use of low-level C variable types and UDP allows for impressive bandwidth optimization and low latencies, taking a lot of the strain out of writing netcode and keeping your user's sessions in sync.

Client libraries make managing callbacks and subscriptions easy, often using your languages built in garbage collection to manage subscriptions, unsubscribing when an instance is destroyed.

Verse also has strong user authentications, a permission system, TLS secured connection, a WIP mongoDB storage backend, and tentative support for versioned data, making it easier to store streams of data and program lag compensation systems.

#Verse Fundamentals

##Tag

A tag is your fundamental data type in verse. Each tag is essentially a "value". For the sake of network performance, you're limited to making values one of several C variable types defined in the [Data Type Specification](https://github.com/verse/verse/wiki/Specification-of-Data-Types)

A tag is a "leaf node". You can't attach anything to a tag. Tags are attached-to/contained-in nodes.

##Node

A verse node is a container, containing any number of tags and other nodes.