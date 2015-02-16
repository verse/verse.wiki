#What is verse?

Verse is a protocol for keeping the state of different programs in sync. Similar to how google docs allows multiple users to edit the same document at the same time. Only verse isn't limited to just the web. Client libraries lets your C/C++, Python, and JavaSript programs talk to a verse server and share data with eachother. Write your fast simulation code in C++ and display the results in an interactive web app!

Verse was originally created to allow you to edit 3D data with multiple different tools at the same time. This allows for faster creation of task specific programs, without having to recreate the entire 3D editing toolchain every time. Integrate your experemental animation program with your existing geometry editor, or use your favorite art program to edit textures and see the changes on your model in real time.

![](http://www.quelsolaar.com/verse/loq_and_blender.gif)

Modern verse is pretty different from the original conception as a 3D data interchange format. In the original verse you had geometry "primtitives" and other relativly high level data representations, as opposed to current verse's more generic C variable types as primitives. This, allong with other protocol changes, has broken compatibility with both the original verse protocol and the European Commission's [uni-verse](https://web.archive.org/web/20110718202523/http://www.uni-verse.org/) protocol. Technically this is the verse2 protocol, but since both the original verse and uni-verse are no longer maintained and are losing their web service, we feel confident in taking up the mantle.

New verse is faster then ever, and a simiplified datamodel allows you to store and synchronize any type of data you want instead of just data types that verse explicitly supports.