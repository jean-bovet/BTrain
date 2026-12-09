
**Welcome**

BTrain is my attempt at automating a model railway layout. It is open-source and free to use but still experimental: use it at your own risk!

![Automatic Routing](Assets/switchboard.png)

This [YouTube video](https://youtu.be/XyPod8v5tRU) shows BTrain in action with my still-in-progress layout.

[![BTrain in Action](Assets/video.jpg)](https://youtu.be/XyPod8v5tRU)

BTrain allows the layout to be created quickly with just a few clicks. Each block is connected to another block using curves that can be dragged and dropped.

![Layout Builder](Assets/layout-builder.gif)

BTrain renders many details of the train in the layout, including the position and direction of travel of the locomotive and its wagons and the name of the block. Individual feedbacks located in the block are displayed and expected feedbacks - when BTrain is in charge of monitoring the position of each train.

![Block](Assets/block.png)

Each train's direction, speed, and position is controlled via a dedicated section. A train can follow a predefined route or a random route created on the fly as the train moves through the layout.

![Train](Assets/train.png)

BTrain allows routes to be defined manually or automatically without any effort. Automatic route allows a train to be moved on the layout without the need to define a route ahead of time. The integrated CS 3 simulator simulates the entire layout before connecting to the real CS 3.

![Layout Example](Assets/loop-to-loop.gif)

BTrain allows each locomotive's speed to be measured using 3 feedbacks. This measurement enables the locomotive speed to represent its prototype accurately and ensures all locomotives move at the same speed regardless of their decoder type.

![Speed Measurements](Assets/speed.png)

An embedded Marklin Central 3 station simulator allows BTrain to simulate a layout entirely offline, allowing the development of the layout without connecting to a real Central Station 3 until it is ready.

![Simulator](Assets/simulator.png)

BTrain offers several editors to define the various elements of the layout, such as blocks, turnouts, feedback, trains, locomotive, and much more. Here is the locomotive editor, which automatically retrieves the locomotive defined in the Central Station:

![Locomotives](Assets/locomotives.png)

BTrain allows the user to write powerful scripts without a single line of code. A script is a series of commands that runs a train along a specific user-defined route:

![Scripts](Assets/scripts.png)

BTrain defines several routes:

- Automatic routes that are created automatically when BTrain moves a train from one block to another or when the user asks BTrain to move the train in the layout without any particular destination in mind.
- User-defined routes that the user creates. A powerful editor allows for the user-defined routes to be created in a few minutes:

![Routes](Assets/routes.png)

**Features**

- Easy to use layout editor where blocks and turnouts can be added in one click and linked together by dragging and dropping links between them.
- Locomotive speed, acceleration and direction control.
- Locomotive speed measurements.
- Turnouts state control.
- Automatic or manual routing management of one or more trains simultaneously with collision avoidance and shortest path detection.
- Take into account the length of the train, block, turnout, and feedback position to accurately understand the location of each train to reserve the necessary block to avoid a collision.
- Visual feedback of the exact location of the train, including the locomotive and its wagons, within blocks.
- Unexpected feedback detection.
- Automatic discovery of locomotives.
- Support for Marklin Central Station 3.
- Offline layout simulator to simulate the movement of the trains, including feedbacks and turnouts, without having to connect to a real Central Station 3.

**Known Issues**

- The document does not get marked as "Edited" for some changes.

**Glossary**

- Block: a logical grouping of rails where one and only one train can be present at a time.
- Turnout: an element that guides a train from one rail to another
- Feedback: an element that indicates when a train is present or not
- Transition: any stretch of track between a block and turnout (and any combination of)
- Route: a series of blocks that a train follows

**Build from Source**

To compile BTrain from source, the following versions are required:
- macOS 13.x
- Xcode 14.x

Clone this repository and open the `BTrain.xcodeproj` in Xcode. Hit Command-R and enjoy!

**References**

- [MFX](http://www.skrauss.de/modellbahn/Schienenformat.pdf) (German)
- [Marklin CS2 CAN Protocol version 1.0](https://www.maerklin.de/fileadmin/media/produkte/CS2_can-protokoll_1-0.pdf) (German)
- [Marklin CS2 CAN Protocol version 2.0](https://streaming.maerklin.de/public-media/cs2/cs2CAN-Protokoll-2_0.pdf) (German)
- Thanks to Frans Jacobs for his [open-source project](https://github.com/fransjacobs/model-railway) that inspired me to create the initial command interface to the Central Station.

**Copyrights**

- [Application icon](https://thenounproject.com/icon/train-3130173/) (c) Manaqib S from NounProject.com
- [Undo Provider](https://github.com/LostMoa/UndoProviderExample) (c) 2020 by Matthaus Woolard
- [Custom Slider](https://betterprogramming.pub/reusable-components-in-swiftui-custom-sliders-8c115914b856) (c) 2020 Aubree Quiroz
- [GraphicsRenderer](https://github.com/shaps80/GraphicsRenderer) (c) 2016 by [Shaps Benkau](https://github.com/shaps80), MIT license (text below)
- [Swifter](https://github.com/httpswift/swifter) (c) 2014 Damian Kołakowski, BSD-3-Clause license (text below)
- [swift-collections](https://github.com/apple/swift-collections) (OrderedCollections) (c) Apple Inc. and the Swift project authors, Apache License 2.0 with Runtime Library Exception (see below)
- Unit tests use [ViewInspector](https://github.com/nalexn/ViewInspector) by Alexey Naumov
- The locomotive pictures and function icons (in the embedded simulator and the predefined layouts) come from the Märklin Central Station 3.
    
**Third-Party Licenses**

*GraphicsRenderer* (MIT):

> Copyright (c) 2016 Shaps Benkau
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

*Swifter* (BSD-3-Clause):

> Copyright (c) 2014, Damian Kołakowski. All rights reserved.
>
> Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:
>
> * Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
> * Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
> * Neither the name of the {organization} nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

*swift-collections* (OrderedCollections), licensed under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0) with the Runtime Library Exception (the full text is in the [swift-collections repository](https://github.com/apple/swift-collections/blob/1.0.4/LICENSE.txt); the repository has no NOTICE file):

> Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.
>
> Runtime Library Exception to the Apache 2.0 License: As an exception, if you use this Software to compile your source code and portions of this Software are embedded into the binary product as a result, you may redistribute such product without providing attribution as would otherwise be required by Sections 4(a), 4(b) and 4(d) of the License.

**Privacy**

BTrain collects nothing about its users. It has no analytics, crash reporter, account or update check.

- **Network:** BTrain talks only to the Märklin Central Station 3 whose address you type in, over your local network. The built-in simulator listens locally on your Mac and sends nothing elsewhere.
- **What is stored:** the layout documents you save (blocks, turnouts, trains, routes and settings), as files in the place you choose on your Mac. Nothing is uploaded.
- **Your data:** deleting a layout file deletes its layout data. BTrain's few app settings (for example debug options) stay in the macOS preferences on your Mac and never leave it.
- **Contact:** open an issue in this repository's [issue tracker](https://github.com/jean-bovet/BTrain/issues).

**Copyright 2021-22 Jean Bovet**

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
