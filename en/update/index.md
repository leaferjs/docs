# Changelog

Learn how to [update quickly](../guide/update.md).

[After five years of development and refinement, LeaferJS is now mature and stable.](https://www.leaferjs.com/ui/blog/2026-12-04.html) Our next focus is on growing adoption and expanding use cases. We welcome everyone to be part of this journey.


## 2026 / 12 / 31

> v2.4.0

#### 🍇 Community

Official Repositories

- 🌸 [LeaferJS mascot reference images — join us in creating your own artwork and stories](https://github.com/leaferjs/deer)

- [LeaferJS industry use cases, articles, and examples — aiming to cover 1,000 product scenarios, providing product ideas and technical guidance](https://github.com/leaferjs/leafer-use-cases)

Official Blog

- 🌸 [An Open Letter to AI Model Companies Worldwide](../blog/2026-12-25.md)

Product Showcase

- 🌸 [Photovoltaic SCADA Editor (Open Source)](https://www.leafer.pro/product/view/?vid=7S7A3368) @kakajun

#### 🌿 Optimizations

- 🌸 Non-core subpackages without build artifacts are no longer published to npm. Type definitions have been consolidated, significantly reducing subpackage dependencies.

- 🌸 As LeaferJS has reached maturity, source map files are no longer included in build artifacts, reducing package size.

**Friendly Reminder:** After upgrading, restart your code editor to load the updated type hints in v2.4.0.

#### 🪲 Bug Fixes

-🌸 Fixed an issue where rgba / hsla colors did not support percentage-based alpha values.

- Fixed an occasional error when switching fill from a string to an array of fills.

- Fixed an issue in PathBounds.toTwoPointBounds() where the starting point was not reset when a curve command followed a Z command.

#### 🌷 Thanks for Your Feedback

[@Nxtspace](https://github.com/leaferjs/leafer-ui/issues/922) [@sky31even](https://github.com/leaferjs/leafer/pull/19) [@trackoor](https://github.com/leaferjs/leafer/issues/16) [@DBrotkatze](https://github.com/leaferjs/leafer-in/pull/24)

## 2026 / 12 / 23

> v2.3.6


#### 🍇 Community

Website Revamp

- 🌸 Redesigned the official website homepage and [GitHub README](https://github.com/leaferjs/leafer-ui), introduced a new mascot, and began preparing for global promotion.

Official Blog

- 🌸 [Inside LeaferJS: How Is a Professional Graphics Engine Designed?](../blog/2026-12-10.md)

- 🌸 [Offline Talk: Five Years of Solo Entrepreneurship, from Open Source to Serving Major Tech Companies — Featured by Phoenix News](../blog/2026-12-15.md)

Product Showcase

- 🌸 [LeaferFX UI Framework](https://www.leafer.pro/product/view/?vid=3v297w6w) @BoardOS

- 🌸 [Native Canvas for AI Video Creation](https://github.com/HuebitJ/mirrorCanvas) @HUEBIT AI

- 🌸 [Online AI Image and Vector Design Studio](https://www.leafer.pro/product/view/?vid=3v297w6w) @陈张

#### 🪲 Bug Fixes

- Fixed the missing 'lighter' type in the IBlendMode definition. [#pull/17](https://github.com/leaferjs/leafer/pull/17)

#### 🌷 Thanks for Your Feedback

[@JinGem](https://github.com/leaferjs/leafer/pull/17)

## 2026 / 12 / 08

> v2.3.5

#### 🍇 Community

Official Blog

\- 🌸 [LeaferJS: Five Years of Refinement, Mature and Stable—Create with WorkBuddy](../blog/2026-12-04.md)

\- 🌸 [LeaferJS WebGPU Proposal: Real-Time Rendering and Editing of Tens of Millions of Graphics!](../blog/2026-12-02.md)

\- 🌸 [LeaferJS × Caojuege AI Community: From AI Creation to Commercialization, Together](../blog/2026-11-30.md)

\- 🌸 [Live Talk: How Did I Find Paying Customers as a Solo Founder?](../blog/2026-11-24.md)

\- 🌸 [Helping AI Understand LeaferJS: Reorganizing the Official Skills](../blog/2026-11-23-B.md)

Product Showcase

\- 🌸 [LingCut Infinite Canvas](https://www.leafer.pro/product/view/?vid=7CS3z7C4) @小白不白

\- 🌸 [HuaJuan](https://www.leafer.pro/product/view/?vid=7CwPvC86) @o

\- 🌸 [CanvasForge Editor](https://www.leafer.pro/product/view/?vid=CS8CxC9w) @目遇其色

\- 🌸 [FineImage](https://www.leafer.pro/product/view/?vid=zA86zT87) @Max

\- 🌸 [Yugioh Card](https://www.leafer.pro/product/view/?vid=C3zw4SSz) @kooriookami

\- 🌸 [Magic Wallpaper](https://www.leafer.pro/product/view/?vid=3z6TvSA3) @格子

AI Tools

\- 🌸 [LeaferJS Animation Generator](https://www.leafer.pro/ai/view/?vid=26A66497) @TransWeb

\- 🌸 [LeaferJS Games](https://www.leafer.pro/ai/view/?vid=2Azw847S) @TransWeb

\- 🌸 [LeaferJS Presentations](https://www.leafer.pro/ai/view/?vid=39zT3S7P) @TransWeb

\- 🌸 [LeaferJS Posters](https://www.leafer.pro/ai/view/?vid=3wxAw33x) @TransWeb

<!-- Official PxGrow Plugins

🌸 \- [Flow Editor plugin](https://www.pxgrow.com/plugin/view/?id=10027) released as stable, with visual editing of the gap property -->

#### 🪲 Fixes

\- Fixed an extra square appearing when strokeCap is set on a rectangle with a centered stroke [#914](https://github.com/leaferjs/leafer-ui/issues/914)

\- Fixed resize events still firing after an element is destroyed [#865](https://github.com/leaferjs/leafer-ui/issues/865)

#### 🌷 Thanks for the Feedback

[@dawumusic](https://github.com/dawumusic) [@lanrenbulan](https://github.com/lanrenbulan)

## 2026 / 11 / 10

> v2.3.4

#### 🍇 Community

Website

\- 🌸 Added the [Everyone Can Create](https://www.leaferjs.com/#ai-creator) section to help more people use LeaferJS with AI

\- 🌸 Launched the [AI Video / Short Drama Solutions](https://www.leaferjs.com/#ai-video) section to make video creation more efficient

Showcase

\- 🌸 [ModelFold Studio](https://www.leafer.pro/product/view/?vid=3v297w63): generate editable posters and presentations with a single prompt @刘扬

<!-- Official PxGrow Plugins

🌸 \- [Linker Editor plugin](https://www.pxgrow.com/plugin/view/?id=10015) supports visual editing of straight and orthogonal polyline nodes -->

#### 🌱 New Features

\- 🌸 Added the [HTML node](../plugin/in/html/HTML.md) element, supporting DOM / Vue / React nodes for forms and complex components.

\- 🌸 Added the editor's [multipleSelectLocked](../plugin/in/editor/config/select.md#multipleselect-boolean) option to control whether locked elements can be included in multiple selections

\- 🌸 Improved waypoint behavior for orthogonal polylines in Linker elements

#### 🪲 Fixes

\- Fixed a skia-canvas 3.x bug causing file export errors in Node.js [#918](https://github.com/leaferjs/leafer-ui/issues/918)

\- Fixed children with zIndex accessing a destroyed Watcher during Leafer.destroy() [#917](https://github.com/leaferjs/leafer-ui/issues/917)

\- Fixed @leafer/node@2.3.3 throwing an error on import [#916](https://github.com/leaferjs/leafer-ui/issues/916)

\- Added createCanvas() compatibility for the napi canvas backend in Node.js

#### 🌷 Thanks for the Feedback

[@mercury233](https://github.com/mercury233) [@mozbia](https://github.com/leaferjs/leafer-ui/issues/919) [@lanrenbulan](https://github.com/lanrenbulan) @闰土 @张老爷 @夏先生 @李子 @张雪林

## 2026 / 10 / 30

> v2.3.3

#### 🍇 Community

Showcase

\- 🌸 [Configuration Scene Editor](https://www.leafer.pro/product/view/?vid=3v297w63): an industrial configuration visualization editor @Read

Plugins

\- 🌸 [leafer-text-pro plugin](https://www.leafer.pro/plugin/view/?vid=zwS9w4Cw): powerful rich text with curved text and text wrapping @Ranbow

#### 🌱 New Features

\- 🌸 Added the id subproperty to [position](../reference/UI/position.md#position-ialign-iinset), enabling positioning relative to any element in the parent container

\- 🌸 Added the [lineType](../plugin/in/linker/index.md#linetype-ilinetype) property to Linker elements, supporting straight and polyline connectors

#### 🌷 Thanks for the Feedback

@闰土 @张老爷 @WaterStrong

## 2026 / 10 / 26

> v2.3.2

#### 🍇 Community

Showcase

\- 🌸 [Weibiao Design](https://www.leafer.pro/product/view/?vid=7CS3z7Cz): quickly create digital magazines @李慢慢

\- 🌸 [Jike Design](https://www.leafer.pro/product/view/?vid=CS8CxC93): a free, open-source poster / image design tool @山月印雪

Plugins

\- 🌸 [leafer-x-svg plugin](https://www.leafer.pro/plugin/view/?vid=26468Sz4) 🎉🎉🎉: convert between Leafer objects and SVG @张老爷

Official PxGrow Plugins

\- 🌸 [Video plugin](https://www.pxgrow.com/plugin/view/?id=10012) is now open source: render videos with ease

\- 🌸 [Film plugin](https://www.pxgrow.com/plugin/view/?id=10011) is now open source: render animated images with ease

\- 🌸 [Image Filter plugin](https://www.pxgrow.com/plugin/view/?id=10013) is now open source: easily apply high-performance image filters

#### 🌱 New Features

\- 🌸 Added the [position plugin](../plugin/in/position/index.md) 🎉🎉🎉: use the [position](../reference/UI/position.md#position-ialign-iinset) property for flexible edge and alignment-based positioning

#### 🪲 Fixes

\- Fixed inaccurate positioning when [motionRotation](../reference/UI/motion.md#motionrotation-number-boolean) is `false`

\- Fixed [Film](../plugin/in/film/index.md) elements losing their playback state after forceUpdate()

\- Fixed [Video](../plugin/in/video/index.md) elements losing their playback state after forceUpdate()

#### 🌷 Thanks for the Feedback

@闰土 @张老爷

## 2026 / 10 / 08

> v2.3.1

#### 🪲 Fixes

🌸 \- Fixed the [Linker plugin](https://www.pxgrow.com/plugin/view/?id=10014) failing to run after installation via npm

#### 🌷 Thanks for the Feedback

@dev_chen

## 2026 / 09 / 28

> v2.3.0

#### 🍇 Community

🌸 \- [LeaferJS Open-Source Forest](https://www.leafer.pro/): new plugins and product showcases

Official PxGrow Plugins

🌸 \- [Motion Text plugin](https://www.pxgrow.com/plugin/view/?id=10022) is now open source: easily create text along motion paths

🌸 \- [Linker plugin](https://www.pxgrow.com/plugin/view/?id=10014) is now open source: easily create high-performance connectors

🌸 \- [Transition plugin](https://www.pxgrow.com/plugin/view/?id=10017) is now open source: easily animate gradient colors

🌸 \- [Stroke Sides plugin](https://www.pxgrow.com/plugin/view/?id=10018) is now open source: independently control each side of a rectangle's stroke

#### 🌱 New Features

\- 🌸 The [autoWidth](../plugin/in/flow/Flow/autoWidth.md) and [autoHeight](../plugin/in/flow/Flow/autoHeight.md) properties of auto-layout elements now support percentage units

\- 🌸 Added the editor's [skipNested](../plugin/in/editor/config/select.md#skipnested-boolean) option to skip nested children during selection and prevent accidental selections

\- 🌸 [addAfter()](../reference/display/Group.md#addafter-child-ui-ui-after-ui), [addBefore()](../reference/display/Group.md#addafter-child-ui-ui-after-ui), [addAt()](../reference/display/Group.md#addafter-child-ui-ui-after-ui), [toTop()](../plugin/in/editor/Editor/zIndex.md), and [toBottom()](../plugin/in/editor/Editor/zIndex.md) now respect [zIndex](../reference/UI/zIndex.md)

\- Added a fixed [frame](../reference/UI/leafer.md#frame-frame) property to Frame elements, referencing the Frame itself

#### 🪲 Fixes

\- Fixed rounded corners not applying at the start of a closed path when its start and end points coincide

\- Fixed the [frame](../reference/UI/leafer.md#frame-frame) property not updating promptly after changing parents

\- Fixed resizing path and points properties modifying historical data

\- Fixed gradual transitions between empty values and color values

#### 🌷 Thanks for the Feedback

@张老爷 @闰土

## 2026 / 09 / 17

> v2.2.11

#### 🍇 Community

🌸 \- [LeaferJS Open-Source Forest](https://www.leafer.pro/): the community is live; community plugins and projects will move to the new website

Official PxGrow Plugins

🌸 \- The enhancement plugin series will gradually become open source, with future community plugin requests supported through collaboration and crowdfunding

🌸 \- [Flow Editor plugin](https://www.pxgrow.com/plugin/view/?id=10027) alpha released: easily edit auto-layout elements

#### 🌱 New Features

\- 🌸 Added the persistent [waitParentChange()](../reference/UI/parent.md#waitparentchange-item-function) method, triggered whenever an element's parent changes

\- 🌸 Added support for extending the editing of auto-layout elements

#### 🪲 Fixes

\- Fixed Robot elements without fill being unselectable in the editor

\- Fixed zIndex not taking effect after an element changes parent

\- Fixed automatic sizing of auto-layout elements not working after changing parents

\- Fixed incorrect display when auto-layout elements have zero width and height with padding

\- Fixed auto-layout elements not appearing when automatic sizing is enabled without base width and height

#### 🌷 Thanks for the Feedback

@张老爷 @闰土

## 2026 / 09 / 04

> v2.2.10

#### 🍇 Community

🌸 \- [Rich Text: Figma-style text editing plugin](https://github.com/ZhengNan-coder/leafer-x-richText) @🌎

🌸 \- [Docen: Online Office Document Editor](https://github.com/DemoMacro/docen) @dd

\- [WMF and EMF+ metafile rendering plugin](https://www.npmjs.com/package/leafer-x-metafile) @dd

🌸 \- [LeaferJS Open-Source Forest](https://www.leafer.pro/): the community is ready

#### 🌱 New Features

\- 🌸 Text elements now support radial and conic gradient fills

\- 🌸 Added the [wordSpacing](../reference/display/Text.md#wordspacing-number-iunitdata) property to Text elements

\- Added the [Background Runner plugin](https://www.pxgrow.com/plugin/view/?id=10004) to the [leafer](../guide/install/leafer/start.md) full package

#### 🪲 Fixes

\- Fixed accented Latin letters being classified as CJK, causing unexpected line breaks [@Nuage1234](https://github.com/leaferjs/leafer-ui/issues/901)

#### 🌷 Thanks for the Feedback

[@lanrenbulan](https://github.com/leaferjs/leafer-ui/issues/895) [@ZhengNan-coder](https://github.com/leaferjs/leafer-ui/issues/909) [@FZliweiliang](https://github.com/leaferjs/leafer-ui/issues/898) [@s836064858](https://github.com/leaferjs/leafer-ui/issues/785) [@amourlemon](https://github.com/leaferjs/leafer-ui/issues/320)

## 2026 / 08 / 03

> v2.2.9

#### 🍇 Community

AI-Assisted Development Showcase

🌸 \- [Online architectural drawing and 3D preview](https://nxtspace.github.io/Nxtspace-Web/#/editor) @Nxtspace

🌸 \- [PageFlow: view every page of a website on an infinite canvas](https://github.com/fitoe/unplugin-pageflow) [Documentation](https://fitoe.github.io/unplugin-pageflow/) @纪中庆

🌸 \- Ported LeaferJS to a custom small language created with AI @梦多

The following official PxGrow plugins are now stable

🌸 \- [Background Runner plugin](https://www.pxgrow.com/plugin/view/?id=10004) is officially open source 🎉🎉🎉

🌸 \- [Ruler plugin](https://www.pxgrow.com/plugin/view/?id=10025): easily add professional rulers

🌸 \- [Linker Editor plugin](https://www.pxgrow.com/plugin/view/?id=10015): easily create and edit connectors, with text support

\- [Motion Editor plugin](https://www.pxgrow.com/plugin/view/?id=10024): easily edit motion elements

\- [Mask Editor plugin](https://www.pxgrow.com/plugin/view/?id=10023): easily edit graphic masks

\- [Shape Editor plugin](https://www.pxgrow.com/plugin/view/?id=10020): easily add shape editing

\- [Points Editor plugin](https://www.pxgrow.com/plugin/view/?id=10021): easily edit graphic nodes

#### 🪲 Fixes

\- 🌸 Fixed close events not firing for all groups when closing deeply nested groups

\- 🌸 Fixed rendering artifacts when zooming if more than half of a bright element extends beyond a Frame

\- Fixed motion not supporting negative values

\- Fixed edit tools and inner editors triggering update simultaneously

#### 🌷 Thanks for the Feedback

[@Nxtspace](https://github.com/leaferjs/leafer-ui/issues/896) [@lanrenbulan](https://github.com/leaferjs/leafer-ui/issues/889) @闰土

## 2026 / 07 / 30

> v2.2.7

#### 🌱 New Features

\- 🌸 Added Leafer's [trackChanges](../reference/config/app/base.md#trackchanges-boolean) option to significantly reduce overhead in games and industrial applications

\- 🌸 Added the motionAround parameter to [getMotionPoint](../reference/UI/getMotionPoint.md)

#### 🪲 Fixes

\- 🌸 Fixed other elements taking hit-testing priority over masked group elements

\- Fixed [hitThrough](../reference/UI/hit.md#hitthrough-ihitthrough) elements being unable to penetrate multiple parent levels

\- Fixed a possible infinite update loop when auto-sized images are used with the text effects plugin

#### 🌿 Improvements

\- 🌸 Groups without editable children can now be marquee-selected even when hitChildren is true

#### 🌷 Thanks for the Feedback

[@Shooter-oss](https://github.com/leaferjs/leafer-ui/issues/893) [@zwz661216](https://github.com/leaferjs/leafer-ui/issues/888) @dev_chen @闰土 @进击的钢铁侠

## 2026 / 07 / 28

> v2.2.6

#### 🌱 New Features

\- 🌸 Added the [motionAround](../reference/UI/motion.md#motionaround-ialign-iunitpointdata) property for motion paths, aligning an element's internal [around](../reference/UI/around.md) point with its motion position

\- 🌸 The curve property of [Line](../reference/display/Line.md#curve-ipointscurve) and [Polygon](../reference/display/Polygon.md#curve-ipointscurve) elements now supports custom curve types

#### 🪲 Fixes

\- 🌸 Fixed shadow blend modes not taking effect under certain conditions

#### 🌷 Thanks for the Feedback

@小志

## 2026 / 07 / 24

> v2.2.5

#### 🪲 Fixes

\- 🌸 Fixed inaccurate hit testing for masks containing multiple levels of elements

#### 🌷 Thanks for the Feedback

@闰土

## 2026 / 07 / 21

> v2.2.4

#### 🌱 New Features

\- 🌸 The editor's [boxSelect](../plugin/in/editor/config/select.md#boxselect-boolean-hit-includes) option now supports the 'includes' containment mode

#### 🪲 Fixes

\- 🌸 Fixed selection bounds growing after zooming when an element uses [strokeScaleFixed](../reference/UI/stroke.md#strokescalefixed-zoom-in-number-boolean)

\- 🌸 Fixed overly large hit bounds when marquee-selecting [Group](../reference/display/Group.md) elements in the editor

\- 🌸 Fixed motion path Z commands not being included in the total path length

\- Fixed unexpected counterclockwise closing angles when converting [Ellipse](../reference/display/Ellipse.md) rings to curves

#### 🌿 Improvements

\- 🌸 Improved the direction and order of [Ellipse](../reference/display/Ellipse.md) ring paths to follow their natural direction

\- Improved marquee selection: editable groups must set hitChildren to false to prevent selecting both parents and children

#### 🌷 Thanks for the Feedback

[@Shooter-oss](https://github.com/leaferjs/leafer-ui/issues/890) @闰土

## 2026 / 07 / 17

> v2.2.3

#### 🍇 Community

Official PxGrow Plugins

\- 🌸 [Video plugin](https://www.pxgrow.com/plugin/view/?id=10012): render videos with ease

\- 🌸 [Ruler plugin](https://www.pxgrow.com/plugin/view/?id=10025): easily add professional rulers

#### 🌱 New Features

\- 🌸 Added the [frame](../reference/UI/leafer.md#frame-frame) property, automatically referencing the Frame containing an element

\- 🌸 Added the 'single' value to [editable](../reference/UI/editable.md), allowing only individual selection of the element

#### 🪲 Fixes

\- 🌸 Fixed offset selection outlines for points-based straight lines when [editBoxType](../plugin/in/editor/config/select.md#editboxtype-box-stroke) is 'stroke'

#### 🌷 Thanks for the Feedback

[@yy8z7](https://github.com/leaferjs/leafer-ui/issues/206) [@overdev-l](https://github.com/leaferjs/leafer-ui/issues/35) @闰土

## 2026 / 07 / 14

> v2.2.2

#### 🍇 Community

Official PxGrow Plugins

\- 🌸 [Mask Editor plugin](https://www.pxgrow.com/plugin/view/?id=10023): easily edit graphic masks

\- 🌸 [Linker Editor plugin](https://www.pxgrow.com/plugin/view/?id=10015): easily create and edit connectors

\- 🌸 [Motion Editor plugin](https://www.pxgrow.com/plugin/view/?id=10024): easily edit motion elements

#### 🌱 New Features

\- 🌸 Added the [hitThrough](../reference/UI/hit.md#hitthrough-ihitthrough) property, allowing hit testing through covering elements

\- 🌸 Added three update types to [forceUpdate()](../reference/UI/forceUpdate.md), allowing updates without property change events

\- 🌸 Added [getEditBoxPoint()](../plugin/in/editor/InnerEditor.md#geteditboxpoint-edittargetpoint-ipointdata-change-boolean-ipointdata) and [getEditTargetPoint()](../plugin/in/editor/InnerEditor.md#getedittargetpoint-editboxpoint-ipointdata-change-boolean-ipointdata) methods for internal coordinate conversion in edit tools

#### 🌷 Thanks for the Feedback

[@zwz661216](https://github.com/leaferjs/leafer-ui/issues/888) @闰土

## 2026 / 07 / 10

> v2.2.0

#### 🍇 Community

Open-Source Application Showcase

\- 🌸 [OmniCanvas](https://github.com/ye971829766/OmniCanvas): an AI agent-powered design creation engine [@ye971829766](https://github.com/ye971829766)

Official PxGrow Plugins

\- 🌸 [Shape Editor plugin](https://www.pxgrow.com/plugin/view/?id=10020): easily add shape editing

\- 🌸 [Points Editor plugin](https://www.pxgrow.com/plugin/view/?id=10021): easily edit graphic nodes

\- 🌸 [Motion Text plugin](https://www.pxgrow.com/plugin/view/?id=10022): easily create text along motion paths

#### 🪲 Fixes

\- 🌸 Fixed missing rotation direction when motion is 0 on a motion path

\- 🌸 Fixed elements disappearing when motion exceeds the total path length

#### 🌷 Thanks for the Feedback

[@18398773590](https://github.com/leaferjs/leafer-ui/issues/452) [@3400442579](https://github.com/leaferjs/leafer-ui/issues/91) @小志 @闰土

## 2026 / 07 / 07

> v2.1.11

#### 🌱 New Features

\- 🌸 Added the read-only isPointsMode property to [Line](../reference/display/Line.md#ispointsmode-boolean) and [Polygon](../reference/display/Polygon.md#ispointsmode-boolean) elements

#### 🪲 Fixes

\- 🌸 Fixed compatibility issues for some elements when the editor's [editBoxType](../plugin/in/editor/config/select.md#editboxtype-box-stroke) is 'stroke'

#### 🌿 Improvements

\- 🌸 Improved points-related logic to support custom points editing tools

#### 🌷 Thanks for the Feedback

@闰土

## 2026 / 06 / 30

> v2.1.10

#### 🌱 New Features

\- 🌸 Added changeTag to [registerEditTool](../plugin/in/editor/EditTool.md#registeredittool-aliasname-string-changetag-boolean) when registering aliases, allowing the edit tool's name to change as well

\- 🌸 Added [editTarget](../plugin/in/editor/EditTool.md#edittarget-ui) to EditTool to access the element currently being edited

#### 🪲 Fixes

\- 🌸 Fixed rendering artifacts on [Star](../reference/display/Star.md) elements with outside strokes

\- 🌸 Fixed occasional flickering during resizing when the editor's editSize is 'scale'

#### 🌿 Improvements

\- 🌸 The edit box origin now consistently follows the element's boxBounds origin, preventing control point offsets

#### 🌷 Thanks for the Feedback

@闰土 @田家二少

## 2026 / 06 / 23

> v2.1.8

#### 🌱 New Features

\- 🌸 Added the relative parameter to [resizeWidth()](../reference/UI/resize.md#resizewidth-width-number) / [resizeHeight()](../reference/UI/resize.md#resizewidth-width-number)

\- 🌸 [Point](../reference/math/Point.md#rotateof-origin-ipointdata-rotation-number-radiusx-number-radiusy-number-point) now supports rotation around an ellipse

\- 🌸 [EditTool](../plugin/in/editor/EditTool.md#registeredittool-aliasname-string-changetag-boolean) now supports registering aliases

\- Added [DragEvent.ANIMATE](../reference/event/ui/Drag.md#dragevent-animate) for the reset animation after dragging ends

#### 🪲 Fixes

\- 🌸 Fixed unexpected behavior of [resizeWidth()](../reference/UI/resize.md#resizewidth-width-number) / [resizeHeight()](../reference/UI/resize.md#resizewidth-width-number) for path elements

\- 🌸 Fixed zIndex updates not taking effect promptly on auto-layout elements

\- 🌸 Fixed mirrored flickering when dragging very large elements with drag bounds

\- Fixed elements with drag bounds not shrinking to their minimum size when the pointer moves outside the allowed region

#### 🌿 Improvements

\- 🌸 Improved the LeaferJS repository's build configuration

#### 🌷 Thanks for the Feedback

[@bvvy](https://github.com/bvvy) @闰土 @6oosen @风

## 2026 / 06 / 16

> v2.1.7

#### 🌱 New Features

\- 🌸 Ellipse elements now support [closed](../reference/display/Ellipse.md#closed-boolean); setting it to false draws open arcs with lower overhead

#### 🪲 Fixes

\- 🌸 Fixed updates to auto-layout image elements not triggering parent layout updates

\- 🌸 Fixed errors when using the view plugin without the animate dependency after empty methods were removed in the previous release

#### 🌿 Improvements

\- 🌸 Improved handling of Ellipse edge cases to support custom shape editing tools

#### 🌷 Thanks for the Feedback

@小志 @6oosen

## 2026 / 06 / 12

> v2.1.6

#### 🍇 Community

Product Showcase

\- 🌸 [Pixel Motion](https://www.pxrun.com): professional short educational animations @张老爷

\- 🌸 [LingCut](https://lingcut.ytop.cc): an infinite canvas for AI short drama creation @A姜

\- 🌸 [ER Diagram](https://erdiagram.dev): visual database design @梦多

#### 🌱 New Features

\- 🌸 Added [move.scrollLimit](../reference/config/app/move.md#move-scrolllimit-smooth-stop) to configure behavior when scrolling beyond allowed bounds

#### 🪲 Fixes

\- 🌸 Fixed hit bounds becoming invalid when adding shadows after hover with hit type 'pixel'

\- 🌸 Fixed possible errors when mask is 'grayscale'

\- Fixed unexpected cornerRadius behavior for elements containing multiple closed paths

#### 🌿 Improvements

\- 🌸 The default editOuter lookup now prioritizes the element's tag + 'EditTool'

\- 🌸 Improved variable naming and other issues [@bvvy](https://github.com/bvvy)

\- Replaced overridable empty methods with TypeScript declarations, reducing the minified file by 2 KB

\- Added high-performance brush-based geometric texture extensions for fill and improved opacity behavior

#### 🌷 Thanks for the Feedback

[ZhengNan-coder](https://github.com/leaferjs/leafer-ui/issues/867) [@fanliang-liu](https://github.com/leaferjs/leafer-ui/issues/871) @闰土

## 2026 / 06 / 02

> v2.1.4

#### 🌱 New Features

\- 🌸 Added the editor's [editBoxType](../plugin/in/editor/config/select.md#editboxtype-box-stroke) option to use an element's stroke bounds as its edit box

\- 🌸 Added the editor's [hoverPathType](../plugin/in/editor/config/style.md#hoverpathtype-path-render-path-box-stroke) option to use an element's bounds as its hover outline

\- Added element bounds as a selected outline type in the editor's [selectedPathType](../plugin/in/editor/config/style.md#selectedpathtype-path-render-path-box-stroke) option

#### 🪲 Fixes

\- 🌸 Fixed SVG path parsing when S, s, T, or t is not preceded by a curve command

\- Fixed SVG path parsing with only consecutive m commands

#### 🌷 Thanks for the Feedback

@小志 @闰土

## 2026 / 06 / 01

> v2.1.3

#### 🪲 Fixes

\- 🌸 Fixed SVG path parsing with multiple coordinates after M / m and repeated M / m commands

#### 🌿 Improvements

\- 🌸 Improved stroke / render bounds update performance when moving selected elements

\- 🌸 Added high-performance brush texture extensions for stroke

#### 🌷 Thanks for the Feedback

@小志 @闰土

## 2026 / 05 / 26

> v2.1.2

#### 🍇 Community

\- 🌸 [Online GenCAD Viewer](https://github.com/easyeda/online-gencad-viewer) [Live Demo](https://pcbtool.net/tools/online-gencad-viewer.html) [@EasyEDA](https://github.com/easyeda2021)

#### 🪲 Fixes

\- 🌸 Fixed SVG path parsing of multiple coordinates following M / m commands

\- 🌸 Fixed Text fills turning black when their opacity is set to 0%

\- 🌸 Fixed a missing stroke edge on Polygon elements drawn with points

\- Fixed incorrect Text dimensions when lineHeight is 0.9

\- Fixed incorrect arrow direction for Path elements using arc commands that were not converted to curves

#### 🌿 Improvements

\- 🌸 Added brush texture extensions for stroke

\- 🌸 Avoid enlarging render bounds for non-miter strokeJoin values to reduce overhead

#### 🌷 Thanks for the Feedback

[@bgyh2003](https://github.com/leaferjs/leafer-ui/issues/844) [@parox2014](https://github.com/leaferjs/leafer-ui/issues/842) [@NEXINEW](https://github.com/leaferjs/leafer-ui/issues/860) @小志 @闰土 @李子

## 2026 / 04 / 20

> v2.1.0

#### 🍇 Community

\- 🌸 Initial English documentation translation completed with AI assistance; community proofreading is welcome 🎉🎉🎉

\- 🌸 [leafer-x-echarts](https://www.npmjs.com/package/leafer-x-echarts): ECharts plugin [@sedrew](https://github.com/sedrew)

#### 📙 Open-Source Stories

\- 🌸 [Can't Afford Canva? We Built an Open-Source Online Designer with LeaferJS](../blog/2026-04-09.md) @Gzm Design

#### 🌱 New Features

\- 🌸 Added startAngle to [Polygon](../reference/display/Polygon.md#startangle-number) and [Star](../reference/display/Star.md#startangle-number) to offset the starting angle

#### 🪲 Fixes

\- 🌸 Fixed [dragBounds](../reference/UI/dragBounds.md) occasionally failing to constrain dragging

\- Fixed text jumping during editor resizing because lineHeight and letterSpacing were not scaled together

\- Added Douyin Mini Program compatibility for some features [#832](https://github.com/leaferjs/leafer-ui/issues/832)

#### 🌷 Thanks for the Feedback

[@13191868165](https://github.com/leaferjs/leafer-ui/issues/832) [@zmb95](https://github.com/leaferjs/leafer-ui/issues/825) [@FZliweiliang](https://github.com/leaferjs/leafer-ui/issues/831) @小丑的尾巴不见了 @小志

## 2026 / 04 / 03

> v2.0.8

#### 🪲 Fixes

\- 🌸 Fixed path corner rounding not working when curve control points coincide with path coordinates

> v2.0.7

#### 🌱 New Features

\- 🌸 [Path corner rounding plugin](../plugin/in/corner/index.md) released 🎉🎉🎉

\- 🌸 [Ellipse](../reference/display/Ellipse.md#cornerradius-number) and [Path](../reference/display/Path.md#cornerradius-number) elements now support rounded corners via [cornerRadius](../reference/UI/corner.md)

#### 🌷 Thanks for the Feedback

@闰土

## 2026 / 03 / 30

> v2.0.6

#### 🍇 Community

\- 🌸 [leafer-react](https://github.com/HanMaXiao/leafer-react) component library launched; interested contributors are welcome @极简主义

\- 🌸 [Asteroid Survivor game](https://asteroid-gurvivor-game.vercel.app/) @极简主义

#### 📙 Open-Source Stories

\- 🌸 [Moving Beyond Heavy 3D: Rebuilding a School Library Seat Selection System with LeaferJS](../blog/2026-03-30.md)

#### 🌱 New Features

\- 🌸 Added the [rotation](../reference/UI/paint/angular.md#rotation-number) property to conic gradients

\- 🌸 Added the [clearProxyData](../reference/UI/proxy.md#clearproxydata-iuiinputdata) interface to elements

#### 🪲 Fixes

\- 🌸 Fixed frequent fill resets temporarily disabling automatic image sizing and causing flicker

#### 🌿 Improvements

\- Removed [Platform.conicGradientRotate90](../reference/UI/paint/angular.md#to-ialign-iunitpointdata) now that the latest Firefox fixes the 90-degree conic gradient rotation issue

#### 🌷 Thanks for the Feedback

[@1L2018](https://github.com/leaferjs/leafer-ui/issues/820) @小志 @闰土

## 2026 / 03 / 24

> v2.0.5

#### 🌱 New Features

\- 🌸 The Node.js backend now supports [skia-canvas](../guide/install/ui/node/start.md) 3.x

> v2.0.4

#### 🍇 Community

\- 🌸 Launched the [Leafer AI Knowledge Base](https://github.com/leaferjs/ai-docs) 🎉🎉🎉, supporting [MCP](https://context7.com/leaferjs/ai-docs) and AI chat for easier AI-assisted coding

\- 🌸 [leafer-x-design-system](https://www.npmjs.com/package/leafer-x-design-system) <badge>Design System Generator</badge> [@q86830-hue](https://github.com/q86830-hue)

\- 🌸 [Shanyue Design](https://github.com/er-shao/ShanyueDesign) <badge>Open-Source Poster Designer</badge> [@田家二少](https://github.com/er-shao)

#### 📙 Open-Source Stories

\- 🌸 [From No Graphics Experience to Launching a Poster Editor: My Love-Hate Journey with LeaferJS](../blog/2026-03-20.md)

#### 🌱 New Features

\- 🌸 [box plugin](../plugin/in/box/index.md) released 🎉🎉🎉: gives basic elements Box capabilities, including child elements

\- 🌸 Added the editor's [onCopy](../plugin/in/editor/config/event.md#oncopy-ieditoroncopy) hook for duplicating elements by holding Alt while dragging

\- 🌸 Added editor configuration for the Shift + [arrow key step size](../plugin/in/editor/config/event.md#arrowstep-number)

\- Exposed the application's [wheel.delta](../reference/config/app/wheel.md#wheel-delta-ipointdata) option for calibrating the baseline delta speed

\- Added the application's [shadowDOM](../reference/config/app/canvas.md#shadowdom-boolean) option for microfrontend environments

#### 🪲 Fixes

\- 🌸 Fixed out-of-memory errors on some devices when frequently dragging images in Mini Programs

\- 🌸 Fixed inaccurate width calculations for split emoji characters

\- Fixed inaccurate editing after scrolling elements with scrollbars

\- Fixed inaccurate distance values from [getBoxPoint()](../reference/UI/point/index.md#getboxpoint-worldpoint-ipointdata-relative-ui-distance-boolean-ipointdata)

\- Fixed [BoundsEvent.WORLD](../reference/event/basic/Bounds.md#boundsevent-world) not passing the element

#### 🌿 Improvements

\- 🌸 Internal coordinates of scrollable elements no longer include scroll offsets; handle them manually to avoid editing issues

Added a virtual content coordinate system for content within scrollable areas; conversion methods will follow

#### 🌷 Thanks for the Feedback

[@rojer95](https://github.com/leaferjs/leafer-ui/issues/810) [@kekesita](https://github.com/leaferjs/leafer-ui/issues/805) [@liesauer](https://github.com/leaferjs/leafer-in/issues/20) @闰土 @小志 @王进元 @哆啦C梦昵称要长才能测出BUG啦

## 2026 / 03 / 09

> v2.0.3

Build AI Infinite Canvases Faster

#### 🍇 Community

Official PxGrow Plugins 🎉🎉🎉

\- 🌸 [Linker](https://www.pxgrow.com/plugin/view/?id=10014) v1.0.0-beta released: high-performance connector elements

\- 🌸 [Image Filter](https://www.pxgrow.com/plugin/view/?id=10013) v1.0.0-beta released: easily apply image filters

\- 🌸 [Vector Lighter](https://www.pxgrow.com/plugin/view/?id=10007) v1.0.0-beta released: smooth shadow rendering for complex vectors

#### 🌱 New Features

\- 🌸 [scale-fixed plugin](../plugin/in/scale-fixed/index.md) released 🎉🎉🎉

\- 🌸 Added [scaleFixed](../reference/UI/scaleFixed.md) to fix an element's global scale independently of view zoom

\- 🌸 Arrows now support [resizing](../plugin/in/arrow/index.md#箭头大小放大2倍), [rotation](../plugin/in/arrow/index.md#箭头增量旋转30度), and custom [filled arrows](../plugin/in/arrow/index.md#注册自定义箭头样式)

\- Arrow elements now support [fixed stroke width](../reference/UI/stroke.md#strokescalefixed-zoom-in-number-boolean), automatically updating paths and arrow sizes during zooming

\- Added [asPath()](../reference/UI/getPath.md#aspath-curve-boolean-pathforrender-boolean-ipathcommanddata) to quickly convert elements into path elements

\- Added [editConfig](../plugin/in/editor/EditTool.md#editconfig-ieditorconfig) to editTool and innerEditor tools to temporarily override editor settings

\- Added Leafer's [cacheId](../reference/display/Leafer.md#cacheid-boolean) and [cacheInnerId](../reference/display/Leafer.md#cacheid-boolean) properties to cache IDs on element creation and speed up queries

\- Added Bounds.[getPoint()](../reference/math/Bounds.md#getpoint-around-iaround-onlyboxsize-boolean-to-ipointdata-ipointdata) to get coordinates at a specified alignment

#### 🪲 Fixes

\- 🌸 Fixed rendering artifacts on devices with fractional pixelRatio when the App's view is a canvas

\- Fixed the editor forcibly changing dim and bright even when dimOthers is not configured

\- Fixed middle control points showing a rotation cursor when rotation is disabled in the editor

\- Fixed identical coordinates causing incorrect arrow direction

\- Fixed arrows not working on unconverted [Ellipse](../reference/display/Ellipse.md) elements; paths are now converted internally

#### 🌿 Improvements

\- 🌸 Added [strokeScaleFixed](../reference/UI/stroke.md#strokescalefixed-zoom-in-number-boolean) to replace strokeWidthFixed, with backward compatibility

#### 🌷 Thanks for the Feedback

[@Nxtspace](https://github.com/Nxtspace) [@terminus318](https://github.com/terminus318) [@Shooter-oss](https://github.com/Shooter-oss) [@18398773590](https://github.com/leaferjs/leafer-ui/issues/446) [@johnnhan](https://github.com/leaferjs/leafer-ui/issues/416) @小志 @闰土 @走到群众中去 @hyh @李子

## 2026 / 02 / 24

> v2.0.2

#### 🍇 Community

<!--
Official PxGrow Plugins 🎉🎉🎉

\- 🌸 [Quantum Viewport](https://www.pxgrow.com/plugin/view/?id=10008) v1.0.0 released: easily zoom scenes with millions of elements

\- 🌸 [Regions Lighter](https://www.pxgrow.com/plugin/view/?id=10016) v1.0.0-beta released: independently render multiple animated regions

\- 🌸 [Film](https://www.pxgrow.com/plugin/view/?id=10011) v1.0.0-beta released: easily render animated images

\- 🌸 [Tiler](https://www.pxgrow.com/plugin/view/?id=10001) v1.0.0 released: easily edit image tiling

\- [Gradient Editor](https://www.pxgrow.com/plugin/view/?id=10010) v1.0.0-beta.2 released

\- [Path Editor](https://www.pxgrow.com/plugin/view/?id=10009) v1.0.4 released

\- [Image Lighter](https://www.pxgrow.com/plugin/view/?id=10006) v1.0.6 released

\- [Clipper](https://www.pxgrow.com/plugin/view/?id=10000) v1.0.7 released

Application Showcase 🎉🎉🎉 -->

\- 🌸 [Photo Collage Tool](https://pr.kuaitu.cc/user.html)

\- 🌸 [Puzzle Workshop Game](https://pintugongfan.space.z.ai)

#### 🌱 New Features

\- 🌸 Added [skipJSON](../reference/UI/json.md#skipjson-boolean) to child elements to exclude them from JSON export

\- Exposed [Resource](../reference/resource/Resource.md)'s [queue](../reference/resource/Resource.md#queue-taskprocessor): a global sequential task queue that prevents blocking main-thread rendering

\- Added film and video extension interfaces for image fills

#### 🪲 Fixes

\- 🌸 Fixed DragEvent not firing when an element is dragged for the first time

\- 🌸 Fixed SimulateElement elements being unintentionally included in JSON exports

\- Unregistered tags now produce warnings without blocking execution

#### 🌿 Improvements

\- 🌸 Reduced a possible extra layout pass during view zooming

#### 🌷 Thanks for the Feedback

[@dream-weave](https://github.com/dream-weave) [@rojer95](https://github.com/rojer95) @闰土 @小志 @Mapotato @岁月 @曹建雄

## 2026 / 02 / 10

> v2.0.1

😊 Community plugin packages need compatibility updates for version 2.0. Thank you, everyone!

#### 🍇 Community

<!-- \- 🌸 [Gradient Editor professional plugin](https://www.pxgrow.com/plugin/view/?id=10010) beta released 🎉🎉🎉: visually control color gradients

\- 🌸 [Path Editor professional plugin](https://www.pxgrow.com/plugin/view/?id=10009) v1.0.3 released

\- 🌸 [Viewport Lighter professional plugin](https://www.pxgrow.com/plugin/view/?id=10002) v1.0.5 released

\- 🌸 The Film animated image enhancement plugin is nearing completion @官方 -->

\- 🌸 [Rich Text Editor](https://chenyomi.github.io/leafer-htmltext-edit-website/) beta released 🎉🎉🎉 [@chenyomi
](https://github.com/chenyomi)

#### 🌱 New Features

\- 🌸 The editor's [hoverStyle](../plugin/in/editor/config/style.md#hoverstyle-ipathinputdata) and [selectedStyle](../plugin/in/editor/config/style.md#hoverstyle-ipathinputdata) configurations now support simple shadows

\- 🌸 Three-point polylines now support maximum corner rounding

\- Added the [scroller plugin](https://www.pxgrow.com/plugin/view/?id=10003) to the full plugin package

#### 🪲 Fixes

\- 🌸 Fixed tiled image rendering when the [interlace](../reference/UI/paint/image.md#interlace-number-ipercentdata-iinterlace) value is 0

\- 🌸 Fixed zero width / height being treated as automatic sizing

\- Fixed package names being ignored when creating template projects under certain conditions 👍[@214L](https://github.com/214L)

\- Fixed textOverflow 'hide' not working when only text height is specified

\- Fixed textOverflow 'hide' preventing automatic text sizing

\- Updated the [scroller plugin](https://www.pxgrow.com/plugin/view/?id=10003) for version 2.0 compatibility

#### 🌷 Thanks for the Feedback

[@ranyunlong](https://github.com/ranyunlong) [@dawumusic](https://github.com/dawumusic) [@chenyomi
](https://github.com/chenyomi) [@johnnhan](https://github.com/johnnhan) [@liesauer](https://github.com/liesauer) [@Xdy1579883916](https://github.com/Xdy1579883916) [@ZhengNan-coder](https://github.com/ZhengNan-coder) @小志 @闰土 @Mapotato @走到群众中去

## 2026 / 01 / 23

> v2.0.0

#### 🍇 Community

<!-- \- 🌸 [Light-Speed Engine · Image Lighter plugin](https://www.pxgrow.com/plugin/view/?id=10006) stable released 🎉🎉🎉: automatic on-demand loading of tiled and LOD images

\- 🌸 [Light-Speed Engine · Viewport Lighter plugin](https://www.pxgrow.com/plugin/view/?id=10002) v1.0.3 released

\- 🌸 [Path Editor professional plugin](https://www.pxgrow.com/plugin/view/?id=10009) v1.0.1 released -->

\- 🌸 [Integrated Information Management System](https://github.com/omni-system-creator/omni) is open source [Live Demo](https://os.jinlan.info) @大蜻蜓队长

\- 🌸 [leafer-x-dotwuxian](https://www.npmjs.com/package/leafer-x-dotwuxian): infinite dot grid plugin [@scory01](https://github.com/scory01)

\- 🌸 [leafer-canvas-player](https://www.npmjs.com/package/leafer-canvas-player): video player [@rideWind97](https://github.com/rideWind97)

\- 🌸 [leafer-connector](https://www.npmjs.com/package/leafer-connector): enhanced connector plugin [@rideWind97](https://github.com/rideWind97)

#### 🌱 New Features

\- 🌸 Added [interlace](../reference/UI/paint/image.md#interlace-number-ipercentdata-iinterlace) for staggered image tiling

\- 🌸 Added [config.move.scrollSpread](../reference/config/app/move.md#move-scrollspread-ifournumber) to slightly extend the boundary when restricting scrolling

\- 🌸 Added [clip.rotation](../reference/UI/export.md#export) to the image export clip parameter for rotating the crop region

#### 🪲 Fixes

\- 🌸 Fixed a brief jitter when using pixel hit testing

\- 🌸 Fixed unexpected rendering of masks without width and height

\- 🌸 Fixed garbled text when letterSpacing is an object with a value of 0

\- Fixed Ellipse arc paths failing to close

\- Fixed image dragging artifacts on some Android devices

\- Fixed automatic tasks being canceled or executed repeatedly

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) [@kekesita](https://github.com/kekesita) [@wucc26](https://github.com/wucc26) [@paiDaXing-web](https://github.com/paiDaXing-web) @小志 @闰土 @走到群众中去 @大隐隐于地球 @南橘北枳 @张老爷 @Rainbow

## 2025 / 12 / 27

> v1.12.2

#### 🍇 Community

\- 🌸 [Box Scrollbar scroller plugin](https://www.pxgrow.com/plugin/view/?id=10003) is officially open source; v1.0.1 released 🎉🎉🎉

<!-- \- 🌸 [Path Editor professional plugin](https://www.pxgrow.com/plugin/view/?id=10009) v1.0.0 officially released: professional path creation and editing 🎉🎉🎉 -->

\- 🌸 A community member has completed an initial Leafer Flutter port 👍👍👍

#### 🌱 New Features

\- 🌸 Added native-like page scrolling [inertia animations](../reference/config/app/move.md#move-draganimate-boolean) to simulate a mobile [document browsing viewport](../guide/advanced/viewport.md#document-视口类型)

\- 🌸 Improved performance when scaling many images simultaneously

\- 🌸 Added the editor's [selectedPathType](../plugin/in/editor/config/style.md#selectedpathtype-path-render-path) outline type option

\- Added [MoveEvent.DRAG_ANIMATE](../reference/event/ui/Move.md#moveevent-drag-animate) for page dragging inertia animations

\- When an App's view is a div, it now creates its own nested div as a canvas stand-in instead of using the parent element

\- Added leafer-app-view and leader-canvas-view class names to distinguish application canvas DOM elements

\- On mobile, two-finger element scaling can now use the element's center when the editor's around option is configured

\- Added includeDelay to Animate.[seek()](../plugin/in/animate/Animate/seek.md)

\- Added the animation [jump](../plugin/in/animate/options/jump.md) option to jump to the first frame before delaying

#### 🪲 Fixes

\- 🌸 Fixed one-pixel jumps for outside strokes and text with animations under certain styles

\- 🌸 Fixed frequent view jumps with scroll 'limit' on small pages

\- 🌸 Fixed inaccurate second use of the view control plugin after specifying a separate zoom layer

\- Fixed unclosed basic element paths by closing Rect and Ellipse path data

\- Fixed incorrect ScrollBar hover behavior when the App has padding

\- Fixed two identical animations drifting out of sync over time

\- Fixed motion paths not completing the Z closing command at 100%

\- Fixed motion strokes not working on Rect elements

#### 🌿 Improvements

\- 🌸 Improved hitRadius hit-testing performance

\- The find method now accepts `boolean` return values

\- Ellipses with equal radii are automatically converted to arcs

\- Removed redundant points when converting points to curves

#### 🌷 Thanks for the Feedback

[@kekesita](https://github.com/kekesita) [@ZeeLyn](https://github.com/ZeeLyn) [@mozbia](https://github.com/mozbia) [@kooriookami](https://github.com/kooriookami) [@cc5997151](https://github.com/cc5997151) @hyh @小志 @张老爷 @岁月 @小羽 @小天 @Max @空白 @人美声甜

## 2025 / 12 / 22

> v1.12.1

#### 🪲 Fixes

\- 🌸 Fixed occasional child selection failures in Frame / Box elements with empty fill and overflow 'hide'

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) [@lianyuan008](https://github.com/leaferjs/leafer-ui/issues/709) @Logan

## 2025 / 12 / 11

> v1.12.0

<!-- #### 🍇 Community

\- 🌸 [Light-Speed Engine · Image Lighter plugin](https://www.pxgrow.com/plugin/view/?id=10006) v1.0.0-beta.2 released 🎉🎉🎉: smooth browsing and editing of large images

\- 🌸 [Light-Speed Engine · Viewport Lighter plugin](https://www.pxgrow.com/plugin/view/?id=10002) v1.0.1 released: smooth zooming with 100,000 elements

\- 🌸 [Path Editor professional plugin (Pen Tool)](https://www.pxgrow.com/plugin/view/?id=10009) v1.0.0-beta.2 released, with further refinements

\- [Box Scrollbar plugin](https://www.pxgrow.com/plugin/view/?id=10003) will soon become open source 🎉🎉🎉 -->

#### 🌱 New Features

\- 🌸 Added the application's [usePartLayout](../reference/config/app/base.md#usepartlayout-boolean) option to control partial layout optimization

\- 🌸 Added the application's [useCellRender](../reference/config/app/base.md#usecellrender-boolean) configuration interface for optimizing overlapping rendering of large amounts of repeated content

\- 🌸 The text [textEditing](../reference/display/Text.md#textediting-boolean) state is no longer exported to JSON

#### 🪲 Fixes

\- 🌸 Fixed incorrect hover outlines when editing path elements with different scaleX and scaleY values

\- Fixed errors with empty image URLs

#### 🌷 Thanks for the Feedback

[@Xdy1579883916](https://github.com/Xdy1579883916) @dev_chen @小志 @张老爷 @李维亮 @岁月 @Jerson Suen @阿问 @Max

## 2025 / 12 / 1

> v1.11.2

<!-- #### 🍇 Community

\- 🌸 [Path Editor professional plugin (Pen Tool)](https://www.pxgrow.com/plugin/view/?id=10009) v1.0.0-beta released 🎉🎉🎉 -->

#### 🌱 New Features

\- 🌸 Added external interfaces for the names and types of visual path node control handles

#### 🌷 Thanks for the Feedback

@小志

## 2025 / 11 / 27

> v1.11.1

#### 🍇 Community

<!-- \- 🌸 [Light-Speed Engine · Viewport Lighter plugin](https://www.pxgrow.com/?#plugin) v1.0.0 stable released 🎉🎉🎉 -->

\- 🌸 [WL Draw open-source whiteboard app](https://github.com/warmeaf/wl-draw) 🎉🎉🎉 [Live Demo](https://warmeaf.github.io/wl-draw/) @暖叶

\- 🌸 [leafer-x-effect-text](https://www.npmjs.com/package/leafer-x-effect-text): powerful text effects plugin [Live Demo](https://leafer-x-effect-text.vercel.app/) @Rainbow

<!-- \- 🌸 [Path Editor professional plugin](https://www.pxgrow.com/plugin/view/?id=10009) v1.0.0-alpha.2 released: visually create and edit paths -->

#### 🌱 New Features

\- 🌸 Added [IPathCommandNode](../api/modules.md#ipathcommandnode), a path node command interface for visual editing

\- 🌸 Added [dragging](../reference/event/ui/Pointer.md#dragging-boolean) and [moving](../reference/event/ui/Pointer.md#dragging-boolean) state properties to PointerEvent.MOVE

\- The text editor's [editDom](../plugin/in/text-editor/index.md#editdom-htmldivelement) now has the default CSS class 'leafer-text-editor'

\- Added getItem(index) to the graphics editor

\- Added an optional parameter to Point.[getDistancePoint()](../reference/math/Point.md#getdistancepoint-to-ipointdata-distancenumber-changeto-boolean-fromto-boolean-point) to measure distance from the to position

\- Added Point.[isSame()](../reference/math/Point.md#issame-point-ipointdata-boolean)

#### 🪲 Fixes

\- 🌸 Fixed arrows occasionally failing to re-render when repeatedly toggled

\- Fixed errors when double-clicking empty text with selectAll enabled

\- Improved handling of invalid overflow values to avoid errors

#### 🌷 Thanks for the Feedback

[@Xdy1579883916](https://github.com/Xdy1579883916) [@johnnhan](https://github.com/johnnhan) @暖叶 @xiaou @洋葱

## 2025 / 11 / 12

> v1.10.1

<!-- #### 🍇 Community

\- 🌸 [Light-Speed Engine · Viewport Lighter plugin](https://www.pxgrow.com/?#plugin) enters public beta 🎉🎉🎉: smooth zooming for complex canvases

\- 🌸 [Light-Speed Engine · Image Lighter plugin](https://www.pxgrow.com/?#plugin) enters public beta 🎉🎉🎉: smooth viewing and editing of very large images -->

#### 🪲 Fixes

\- 🌸 Fixed errors when all text fill objects have visible set to false

\- 🌸 Fixed original images not being clipped after zooming in crop mode

#### 🌿 Improvements

\- 🌸 Refactored internal paint calculations to remove redundant properties and reduce memory usage

#### 🌷 Thanks for the Feedback

[@Xdy1579883916](https://github.com/Xdy1579883916) [@bgyh2003](https://github.com/bgyh2003)

## 2025 / 11 / 07

> v1.10.0

#### 🍇 Community

\- 🌸 [leafer-unified](https://www.npmjs.com/package/leafer-unified): one package supporting both Leafer web and Node.js versions [@kooriookami](https://github.com/kooriookami)

#### 🌱 New Features

\- 🌸 Added 'justify-letter' and 'both-letter' character-level justification to [textAlign](../reference/display/Text.md#textalign-itextalign)

\- The editor's [resizeLine](../plugin/in/editor/config/style.md#resizeline-iboxinputdata-iboxinputdata) option now accepts arrays to style each control edge separately

\- Added editor methods [getEditTool()](../plugin/in/editor/Editor/update.md) and [getInnerEditor()](../plugin/in/editor/Editor/innerEditor.md) to directly access tool and inner editor instances

#### 🪲 Fixes

\- 🌸 Fixed hideOnMove not hiding the editor during two-finger move, rotation, and zoom gestures on mobile

\- 🌸 Fixed inaccurate hit testing when children are larger than a rotated Box

\- Fixed errors when operating straight lines after switching to EditTool

\- Fixed the editor's rect opacity not restoring after being set to 0

#### 🌿 Improvements

\- 🌸 Refactored PaintImage and other internal image drawing logic

\- 🌸 Improved original image drawing performance

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) [@johnnhan](https://github.com/johnnhan) [@1LEFT](https://github.com/1LEFT) [@kekesita](https://github.com/kekesita) [@bgyh2003](https://github.com/bgyh2003) [@hcweb](https://github.com/hcweb) [@parox2014](https://github.com/parox2014) [@szw321127](https://github.com/szw321127) [@kekesita](https://github.com/kekesita) [@kooriookami](https://github.com/kooriookami) @闰土 @goosen

## 2025 / 10 / 13

> v1.9.12 (stable)

#### 🪲 Fixes

\- 🌸 Fixed inner editor events not being dispatched to editor after rectThrough was added

#### 🌷 Thanks for the Feedback

@闰土

## 2025 / 10 / 10

> v1.9.11

#### 🪲 Fixes

\- 🌸 Fixed mirroring beyond dragBounds when an element is at the boundary

\- 🌸 Fixed editor control points reappearing after moving or zooming the canvas when hidden in a custom editor plugin's onUpdate

\- 🌸 Fixed inconsistent shadow spread along rectangular elements' width and height

\- Fixed errors when dragging locked elements

\- Fixed hover errors when hitCanvasManager does not exist

#### 🌷 Thanks for the Feedback

[@coderhyh](https://github.com/coderhyh) [@fixji](https://github.com/fixji) [@mozbia](https://github.com/mozbia) [@LazyJoke](https://github.com/LazyJoke) @往昔

## 2025 / 09 / 30

> v1.9.10

<!-- #### 🍇 Community

\- 🌸 [Image Cropping professional plugin](https://www.pxgrow.com/plugin/view/?id=10000) v1.0.4 released, supporting Image, Line, Path, and other elements 🎉🎉🎉 -->

#### 🌱 New Features

\- 🌸 Element [editConfig](../reference/UI/editable.md#editconfig-ieditorconfig) now supports independent hover / hoverStyle settings that take effect immediately

\- 🌸 Image elements now support Rect mode: url must be empty for fill to be included in exported JSON

\- 🌸 Added HTMLText.[decodeText()](../plugin/in/html/index.md#decodetext-text-string-string) and [addUnicodeEntity()](../plugin/in/html/index.md#addunicodeentity-entity-string-iobject-unicode-string) for converting character entities

\- The element [get()](../reference/UI/data.md#get-name-string-ivalue) method now supports type hints

\- Added the graphics editor's [rectThrough](../plugin/in/editor/config/style.md#rectthrough-boolean) option to control event penetration through the rect region

\- Added the graphics editor's [ignorePixelSnap](../plugin/in/editor/config/base.md#ignorepixelsnap-boolean) option to prevent editing jitter caused by [pixel snapping](../reference/config/app/base.md#对齐像素)

#### 🪲 Fixes

\- 🌸 Fixed HTMLText not supporting common HTML entities such as &nbsp;

\- 🌸 Fixed continuous jitter when mirroring with the editor's lockRatio enabled

\- 🌸 Fixed [dragBounds](../reference/UI/dragBounds.md) failing to constrain the four sides when resizing aspect-ratio-locked elements

\- Fixed [pick()](../reference/UI/pick.md) returning the first element from findList even when no element was hit

\- Fixed empty areas in shadows after scaling elements with negative shadow spread

\- Fixed blurred auto-sized SVG images when stretched horizontally after cropping

#### 🌿 Improvements

\- 🌸 Move events for individually selected elements now bubble to editBox and its ancestors

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) [@Han-JuZhongRen](https://github.com/Han-JuZhongRen) [@johnnhan](https://github.com/johnnhan) [@szw321127](https://github.com/szw321127) [@LazyJoke](https://github.com/LazyJoke) @闰土 @Rainbow

## 2025 / 09 / 23

> v1.9.9

<!-- #### 🍇 Community

\- 🌸 [Image Cropping professional plugin](https://www.pxgrow.com/plugin/view/?id=10000) v1.0.3 released 🎉🎉🎉

\- 🌸 [Shadow Transform enhancement plugin](https://www.pxgrow.com/plugin/view/?id=10005) v1.0.0-beta released 🎉🎉🎉 -->

#### 🌱 New Features

\- 🌸 Added scaling support to the skewed shadow interface

#### 🌷 Thanks for the Feedback

@CML @闰土 @Rainbow

## 2025 / 09 / 22

> v1.9.8

#### 🌱 New Features

\- 🌸 Added [singleGesture](../reference/config/app/multiTouch.md#multitouch-singlegesture-boolean-isinglegestureconfig) to multitouch settings to recognize and lock a single gesture

\- 🌸 Gesture-based element moving, scaling, and rotation now respect snapping and constraints

\- 🌸 Added total to [MoveEvent](../reference/event/ui/Move.md#totalx-number) / [ZoomEvent](../reference/event/ui/Zoom.md) / [RotateEvent](../reference/event/ui/Rotate.md#totalrotation-number) to record cumulative changes

\- [renderSpread](../reference/UI/bounds.md#renderspread-ifournumber) now supports independently expanding render bounds in four directions

<!-- \- Added FourNumberHelper for calculations on numbers in four directions -->

\- The ['clipping-path'](../reference/UI/mask.md#mask-boolean-imasktype) mask type now supports outside strokes

\- Added the editor's [diagonalRotateKey](../plugin/in/editor/config/event.md#diagonalrotatekey-ishortcutkeyscheck) option for custom diagonal rotation shortcuts

#### 🪲 Fixes

\- 🌸 Fixed SVG image resolution not updating after cropped images are stretched

\- 🌸 Fixed hoverStyle not restoring without the animation plugin

\- 🌸 Fixed body access errors when initializing from a head script in the latest Firefox

\- Fixed dimOthers briefly flashing canceled elements because feature code ran before beforeSelect blocked selection

\- Fixed text jumping during editing when autoSizeAlign is false

\- Fixed mode errors when destroying an application

#### 🌿 Improvements

\- 🌸 Improved rendering frame-rate control and sampling to avoid dropped frames

\- 🌸 Refactored shadow and render bounds to independently expand in four directions and fit elements tightly

\- 🌸 Shadow shapes now use strokeRenderBounds to reduce the projected area and prevent large offsets from blurring shadows

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) [@ml-bright](https://github.com/ml-bright) [@johnnhan](https://github.com/johnnhan) [@yunxifd](https://github.com/yunxifd) [@margin666](https://github.com/margin666) [@szw321127](https://github.com/szw321127) [@dawumusic](https://github.com/dawumusic) [@thiszhangjin](https://github.com/thiszhangjin) @毛豆花生 @索鸟 @Rainbow @闰土 @dev_chen @hhzzcc

## 2025 / 09 / 11

> v1.9.7

#### 🍇 Community

\- 🌸 [Element Highlighting official plugin](../plugin/in/bright/index.md) released 🎉🎉🎉

<!-- \- 🌸 [Image Cropping professional plugin](https://www.pxgrow.com/plugin/view/?id=10000) officially released 🎉🎉🎉

\- 🌸 [Shadow Transform enhancement plugin](https://www.pxgrow.com/plugin/view/?id=10005) enters private beta

\- [Background Runner enhancement plugin](https://www.pxgrow.com/plugin/view/?id=10004) enters public beta -->

#### 🌱 New Features

\- 🌸 Added [bright](../reference/UI/bright.md) to highlight elements and render them on top; combine with [dim](../reference/UI/dim.md) to fade other elements

\- 🌸 Added the editor's [bright](../plugin/in/editor/config/style.md#bright-boolean) and [dimOthers](../plugin/in/editor/config/style.md#bright-boolean) options to highlight selected elements and fade other content

\- 🌸 Editor point handles and [resizeLine](../plugin/in/editor/config/style.md#resizeline-iboxinputdata) control lines now support the move [pointType](../plugin/in/editor/EditPoint.md#pointtype-ieditpointtype)

\- Added Platform.render(canvas, options) to collect and render topmost elements together

\- Added Matrix.[pixelScale()](../reference/math/Matrix.md#pixelscale-pixelratio-number-matrix) for handling canvas pixel ratio differences

#### 🌷 Thanks for the Feedback

@闰土 @CML

## 2025 / 09 / 08

> v1.9.6

#### 🍇 Community

\- 🌸 [Web-Sport-Data-Overlay](https://github.com/dalang911/Web-Sport-Data-Overlay) [Video Introduction](https://www.bilibili.com/video/BV1m9fEYRE6u/?vd_source=24e87517eebd755a4ebf44acdddf2781) <badge>Create Sports Data Videos Online</badge> [@浪先生](https://github.com/dalang911)

#### 🌱 New Features

\- 🌸 Added App.[mode](../reference/display/App.md#mode-ileafermode) for drawing / painting and preview modes

\- 🌸 Underline objects in [textDecoration](../reference/display/Text.md#textdecoration-itextdecoration) now support offset

\- Added extension support for advanced shadow transformation plugins (skew and rotation)

#### 🪲 Fixes

\- 🌸 Fixed fill objects not taking effect when boxStyle is set after initialization

#### 🌿 Improvements

\- 🌸 Promptly clear recycled temporary canvases after image export to save memory

\- Improved dragBounds constraints during editor resizing

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) [@ml-bright](https://github.com/ml-bright) [@kekesita](https://github.com/kekesita) [@szw321127](https://github.com/szw321127)

## 2025 / 08 / 28

> v1.9.5

#### 🍇 Community

\- 🌸 [leafer-x-polyline-editor](https://www.npmjs.com/package/leafer-x-polyline-editor) <badge>Polyline Editing Plugin</badge> @johnnhan

\- 🌸 [leafer-flow](https://github.com/2992362310/leafer-flow) [Live Demo](https://2992362310.github.io/leafer-flow/) <badge>Excalidraw-style Product</badge> [@GDO](https://github.com/2992362310/leafer-flow)

#### 🌱 New Features

\- 🌸 Added the application's [maxFPS](../reference/config/app/base.md#maxfps-number) option to cap rendering frame rate and reduce overhead

\- 🌸 Application [width](../reference/display/Leafer.md#width-number) / [height](../reference/display/Leafer.md#width-number) can now be reset to empty values for automatic layout

\- 🌸 Added [registerArrow()](../plugin/in/arrow/index.md#registerarrow-name-string-data-ipathdataarrow) for custom arrow styles, with an interface reserved for proportional arrow scaling

\- Added [path()](../plugin/in/arrow/index.md#注册自定义箭头样式) to quickly create a [PathCreator](../reference/path/PathCreator.md) instance and draw paths like Canvas 2D

#### 🪲 Fixes

\- 🌸 Fixed arrow element editing lines differing from Line elements

\- 🌸 Fixed incorrect arrow direction on points-based arrows with rounded corners

\- Fixed cumulative offsets after repeated application zooming since v1.9.2

\- Fixed aliased image drawing in Node.js [#561](https://github.com/leaferjs/leafer-ui/issues/561)

\- Fixed occasional undefined canvasManager errors when destroying applications

#### 🌿 Improvements

\- 🌸 Application zoom levels now align to regular intervals [#584](https://github.com/leaferjs/leafer-ui/issues/584)

\- 🌸 Improved SVG image rendering with integer-scale prerendering to avoid stray colors and darkened lines

\- Improved accuracy when converting arcTo rounded polylines to paths

\- Moved element initialization parameter types into TypeScript declarations to reduce runtime code

#### 🌷 Thanks for the Feedback

[@johnnhan](https://github.com/johnnhan) [@bedphp](https://github.com/bedphp) [@ml-bright](https://github.com/ml-bright) [@Han-JuZhongRen](https://github.com/Han-JuZhongRen) [@ZeeLyn](https://github.com/ZeeLyn) [@chenyomi](https://github.com/chenyomi) @dev_chen @小小城 @hyh

## 2025 / 08 / 14

> v1.9.4

#### 🌱 New Features

\- 🌸 Element properties now return their defaults when set to null or undefined

\- 🌸 Added scroll factors to Box internal / world coordinate conversions

#### 🪲 Fixes

\- 🌸 Fixed inconsistent behavior when scrolling the view vertically by large distances

\- Fixed errors when overflow is null

\- Fixed Box scrollbars occasionally extending beyond their region

\- Fixed elements potentially being dragged outside their containers after Box scrollbars are removed

#### 🌿 Improvements

\- 🌸 Simplified external Box scrolling logic and moved as much code as possible into the plugin

#### 🌷 Thanks for the Feedback

[@johnnhan](https://github.com/johnnhan) [@littleTigerRunRunRun](https://github.com/littleTigerRunRunRun) @dev_chen @SaltedFish @Jerry

## 2025 / 08 / 11

> v1.9.3

<!-- #### 🍇 Community

[Box Scrollbar](https://www.pxgrow.com/plugin/view/?id=10003) official enhancement plugin released 🎉🎉🎉 -->

#### 🌱 New Features

\- 🌸 Added [scrollConfig](../reference/display/Box.md#scrollconfig-iscrollconfig) to [Box](../reference/display/Box.md) / [Frame](../reference/display/Frame.md) for scrollbar configuration

\- 🌸 Added editor hooks [beforeEditOuter](../plugin/in/editor/config/event.md#beforeeditouter-ieditoreditouterdata) / [beforeEditInner](../plugin/in/editor/config/event.md#beforeeditouter-ieditoreditouterdata) to customize how editing tools open

#### 🌷 Thanks for the Feedback

@CML

## 2025 / 08 / 08

> v1.9.2

#### 🌱 New Features

\- 🌸 Added [dragBoundsType](../reference/UI/dragBounds.md#dragboundstype-idragboundstype) to specify whether [dragBounds](../reference/UI/dragBounds.md) applies inside or outside an element

\- 🌸 [Box](../reference/display/Box.md) / [Frame](../reference/display/Frame.md) [overflow](../reference/display/Box.md#overflow-ioverflow) now supports scrollbars via the scroller plugin

\- Added [scrollWorldTransform](../reference/display/Box.md#scrollworldtransform-imatrixwithscaledata) to [Box](../reference/display/Box.md) / [Frame](../reference/display/Frame.md) for the scroll region's transformation matrix

\- Added [PropertyEvent.SCROLL](../reference/event/basic/Property.md#propertyevent-scroll) to listen for scrollX and scrollY changes

\- Added the editor's read-only [targetLeafer](../plugin/in/editor/index.md#targetleafer-leafer) property, returning the Leafer layer containing the target element

#### 🪲 Fixes

\- 🌸 Fixed possible artifacts after browser zoom-out in App single-canvas mode

#### 🌿 Improvements

\- Improved [scroll](../reference/config/app/move.md#move-scroll-boolean-x-y-limit-x-limit-y-limit) interactions with animated stretching at scroll limits

\- Improved [textOverflow](../reference/display/Text.md#textoverflow-ioverflow-string) type hints

\- Element one() and clone() methods now return the corresponding element type

\- Axis-locked movement via [draggable](../reference/UI/draggable.md) no longer runs [dragLimitAnimate](../reference/config/app/pointer.md#pointer-draglimitanimate-boolean-number)

#### 🌷 Thanks for the Feedback

[@HangChengJian](https://github.com/HangChengJian) [@bedphp](https://github.com/bedphp) [@fixji](https://github.com/fixji) @张老爷 @闰土 @第一生产力

## 2025 / 08 / 01

> v1.9.1

#### 🪲 Fixes

\- 🌸 Fixed shadow offsets when exporting cropped content with outside strokes in iOS Safari 18.5 and later

\- 🌸 Fixed the application's pixelRatio option not taking effect

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) @闰土

## 2025 / 07 / 29

> v1.9.0

#### 🍇 Community

[A Canvas Graphics Engine Plugin That Takes Just 1.5 Seconds](https://www.douyin.com/video/7527462651733003578) <badge>Video Creator Feature</badge> @程序员 Rain

[leafer-x-easy-snap](https://www.npmjs.com/package/leafer-x-easy-snap) <badge>Enhanced Snapping Plugin</badge> @Rainbow

[wzq-leafer-ui](https://ext.dcloud.net.cn/plugin?name=wzq-leafer-ui): example of leafer-ui in uni-app using renderjs @王志强

#### 🌱 New Features

\- 🌸 Added [LeaferEvent](../reference/event/basic/Leafer.md#视图事件) [TRANSFORM](../reference/event/basic/Leafer.md#视图事件), [MOVE](../reference/event/basic/Leafer.md#视图事件), [SCALE](../reference/event/basic/Leafer.md#视图事件), ROTATE, and SKEW events for [viewport property](../reference/display/Leafer.md#视口属性-viewport) changes

\- 🌸 Added [hit()](../reference/UI/hit.md#hit-worldpoint-ipointdata-hitradius-number-0-boolean) for quick element hit testing against a point, including a hit radius

\- 🌸 Added [gap](../reference/UI/paint/image.md#gap-igap-ipointgap) for fixed or automatic image tile spacing to fill an element exactly

\- Image tiling now supports controlling tile counts with [repeat](../reference/UI/paint/image.md#repeat-irepeat)

\- Added [freeTransform](../reference/UI/paint/image.md#freetransform-boolean) to tiled images for easier manual editing

\- 🌸 Added Leafer.[pointer.dragLimitAnimate](../reference/config/app/pointer.md#pointer-draglimitanimate-boolean-number) to animate [dragBounds](../reference/UI/dragBounds.md) elements back into place after dragging

\- Added the editor's [dragLimitAnimate](../plugin/in/editor/config/control.md#draglimitanimate-boolean-number) option, overriding [pointer.dragLimitAnimate](../reference/config/app/pointer.md#pointer-draglimitanimate-boolean-number).

\- 🌸 Added editor hooks [multipleSelectKey](../plugin/in/editor/config/event.md#multipleselectkey-ishortcutkeyscheck) and [rotateKey](../plugin/in/editor/config/event.md#multipleselectkey-ishortcutkeyscheck) for custom multiple-selection shortcuts

\- Added the editor's [hideResizeLines](../plugin/in/editor/config/base.md#hideresizelines-boolean) and [hideRotatePoints](../plugin/in/editor/config/base.md#hideresizelines-boolean) options to hide edge control lines and rotation handles

\- An individual fill or stroke object in a multi-style list can now be marked as editing (editing: true)

\- Added UIEvent.isHoldKeys() to detect held shortcut combinations, with a semantic type interface reserved

\- 🌸 Added shadow [scaleFixed](../reference/UI/shadow.md) to keep shadows independent of canvas zoom

#### 🪲 Fixes

\- 🌸 Fixed centered text drifting during resizing with editor 'font-size' mode [#522](https://github.com/leaferjs/leafer-ui/issues/522)

\- 🌸 Fixed incorrect clipped exports with spread shadows [#511](https://github.com/leaferjs/leafer-ui/issues/511)

\- 🌸 Fixed inaccurate click coordinates after transforming the view [#507](https://github.com/leaferjs/leafer-ui/issues/507)

\- Fixed duplicate inner editor and grouping events

\- Fixed upper elements' blendMode not blending with clipping masks

\- Fixed interaction issues with multiple stacked masks when unmasked elements exist below

\- Fixed mask parent bounds calculations when unmasked elements exist below

\- Fixed the move cursor not updating after the first editor selection

\- Fixed errors when manually closing the crop box

\- Fixed zoom() errors when padding is null

#### 🌿 Improvements

\- 🌸 Enabled web image resize optimization to avoid slowdowns when resizing large images

\- 🌸 Leafer's dragAnimate option now supports speed values; recommended range: 0.8–0.95

\- 🌸 Improved selection of non-overlapping children inside Frames: approaching their edges is enough to hit them

\- Auto layout now handles gap values supplied as numeric strings [#544](https://github.com/leaferjs/leafer-ui/issues/544)

\- Addressed the WeChat Mini Program wx.getSystemInfoSync notice [#552](https://github.com/leaferjs/leafer-ui/issues/552)

#### 🌷 Thanks for the Feedback

[@bob-chen](https://github.com/bob-chen) [@HangChengJian](https://github.com/HangChengJian) [@bedphp](https://github.com/bedphp) [@FZliweiliang](https://github.com/FZliweiliang) [@mozbia](https://github.com/mozbia) [@ghfkui](https://github.com/ghfkui) @CML @闰土 @do @Jerry

## 2025 / 06 / 30

> v1.8.0

#### 🌱 New Features

\- 🌸 Multiple strokes now support a per-stroke [style](../reference/UI/stroke.md#子描边属性) for marching ants and simulated inside / center / outside strokes

\- 🌸 Added [scaleFixed](../reference/UI/paint/image.md#scalefixed-boolean) to tiled images to keep their global scale independent of canvas zoom.

\- 🌸 Added the editor's [spread](../plugin/in/editor/config/style.md#spread-number) option to increase the gap between the edit box and the element [#490](https://github.com/leaferjs/leafer-ui/issues/490)

\- Added the [createAttr()](../reference/display/custom/base/attr.md#普通属性) decorator for custom elements and tools, converting properties into getters / setters to avoid missing values

\- Added Group.[childlessJSON](../reference/display/Group.md#childlessjson-boolean) to exclude children from custom element JSON exports

\- Added [renderSpread](../reference/UI/bounds.md#renderspread-ifournumber) to explicitly expand render bounds and prevent artifacts from inaccurate text or other bounds measurements

\- 🌸 Added [isAutoWidth](../reference/UI/size.md#isautowidth-boolean) and [isAutoHeight](../reference/UI/size.md#isautowidth-boolean) to detect automatic sizing

\- Added editor states [gesturing](../plugin/in/editor/Editor/state.md#gesturing-boolean), [moving](../plugin/in/editor/Editor/state.md#gesturing-boolean), [resizing](../plugin/in/editor/Editor/state.md#gesturing-boolean), [rotating](../plugin/in/editor/Editor/state.md#gesturing-boolean), and [skewing](../plugin/in/editor/Editor/state.md#gesturing-boolean)

\- Added the editor's [rotateAround](../plugin/in/editor/config/control.md#rotatearound-around) option for an independent rotation center

\- 🌸 Added [clipSize](../reference/UI/paint/image.md#clipsize-isizedata) in image crop mode to automatically stretch the crop box to fit element dimensions

\- Editor.[openInnerEditor()](../plugin/in/editor/Editor/innerEditor.md) can now directly open an inner editor by name

\- Added error handling to image export, with an error field in the result

\- 🌸 Added scroll plugin interfaces to Box and Frame for upcoming scrollbar support

#### 🪲 Fixes

\- 🌸 Fixed unexpected overflow behavior on Frames with shadow [#482](https://github.com/leaferjs/leafer-ui/issues/482)

\- 🌸 Fixed shadows disappearing after image export in fastShadow mode [#511](https://github.com/leaferjs/leafer-ui/issues/511)

\- 🌸 Fixed images potentially disappearing when origin or around is set [#509](https://github.com/leaferjs/leafer-ui/issues/509)

\- Fixed clipping masks dimming themselves again

\- Fixed animationOut arrays not firing completion events [#481](https://github.com/leaferjs/leafer-ui/issues/481)

\- Fixed the wrong edit tool type being returned when a Line is initially selected [#488](https://github.com/leaferjs/leafer-ui/issues/488)

\- Fixed shadows excluding strokes in some cases [#502](https://github.com/leaferjs/leafer-ui/issues/502)

\- Fixed trim errors after exporting blank images [#501](https://github.com/leaferjs/leafer-ui/issues/501)

#### 🌿 Improvements

\- 🌸 Middle editor handles now rotate around their own centers at 0, 90, 180, and 270 degrees, simplifying styling

#### 🌷 Thanks for the Feedback

[@mozbia](https://github.com/mozbia) [@Xdy1579883916](https://github.com/Xdy1579883916) [@szw321127](https://github.com/szw321127) [@boycy815](https://github.com/boycy815) [@pengjiaxusz](https://github.com/leaferjs/leafer-ui/issues/509) [@bedphp](https://github.com/bedphp) @CML @hhzzcc @毛豆花生 @do @goosen @张老爷 @那时晴天

## 2025 / 06 / 09

> v1.7.0

#### 🍇 Community

\- 🌸 [Simple Image Crop Editor](https://github.com/Xdy1579883916/leafer-x-clip-resize-inner-editor) @Rainbow 🎉🎉🎉

#### 🌱 New Features

\- 🌸 Added scroll-related options to view control [zoom()](../plugin/in/view/index.md#关键方法) to restrict scrolling directions

\- 🌸 Added [config.pointer.type](../reference/config/app/pointer.md#pointertype-mouse-pointer-touch) to specify the native event type

\- Added the editor's [preventEditInner](../plugin/in/editor/config/select.md#preventeditinner-boolean) option to prevent opening an inner editor on double-click

#### 🪲 Fixes

\- 🌸 Fixed ghosting when editing text with the HTML plugin

\- Fixed path resetting for Rect and Box elements

\- Fixed Polygon rendering with both cornerRadius and dashed strokes

\- Fixed the editor's updateEditTool() not updating immediately

\- Fixed transformed rectangles jittering during rotation

#### 🌿 Improvements

\- 🌸 Improved the graphics editor architecture to support inner editors such as image cropping

\- 🌸 Pasted rich text is now stripped of formatting in the text editor

\- The move cursor can now be changed while dragging editor elements

#### 🌷 Thanks for the Feedback

[@18398773590](https://github.com/18398773590) [@FZliweiliang](https://github.com/FZliweiliang) [@27111](https://github.com/27111) [@HangChengJian](https://github.com/HangChengJian) @毛豆花生 @xiaou @李维亮 @人美声甜

## 2025 / 05 / 28

> v1.6.7

#### 🪲 Fixes

\- 🌸 Fixed text editing ghosting during real-time thumbnail export

\- Fixed occasional unwanted wrapping in auto-width text

\- Fixed text editing offsets after browser page scrolling

\- Fixed errors when using arrows

#### 🌿 Improvements

Improved version locking for integrated packages such as [leafer](../guide/install/leafer/start.md), [leafer-game](../guide/install/game/start.md), and [leafer-editor](../guide/install/editor/start.md)

#### 🌷 Thanks for the Feedback

[@FZliweiliang](https://github.com/FZliweiliang) [@minbaby](https://github.com/minbaby) @Rainbow @Run away

## 2025 / 05 / 26

> v1.6.3

#### 🌱 New Features

\- 🌸 Added [BoundsEvent](../reference/event/basic/Bounds.md) for detailed resize and bounds change monitoring, with no overhead when unused

\- 🌸 [on()](../reference/UI/on.md#关键方法), [on\_()](../reference/UI/on.md#关键方法), and [once()](../reference/UI/on.md#关键方法) now support multidimensional arrays for listening to multiple events with different parameters

\- 🌸 Added Bounds.[put()](../reference/math/Bounds.md#put-put-iboundsdata-align-ialign-center-putscale-iputscale) to place bounds at a specified position with automatic alignment and fit / cover scaling

\- Added onlySize to Bounds.[scale()](../reference/math/Bounds.md#scale-scalex-number-scaley-scalex-onlysize-boolean-bounds) to scale width and height only

\- Point.[move()](../reference/math/Point.md#move-x-number-ipointdata-y-number-point) now accepts a coordinate object

\- Added multiTouch to [MoveEvent](../reference/event/ui/Move.md), [ZoomEvent](../reference/event/ui/Zoom.md), and [RotateEvent](../reference/event/ui/Rotate.md) to identify touchscreen dispatch

#### 🪲 Fixes

\- 🌸 Fixed blurry outside text strokes and gaps smaller than 1 px [#143](https://github.com/leaferjs/leafer-ui/issues/143) [#393](https://github.com/leaferjs/leafer-ui/issues/393)

\- 🌸 Fixed incorrect emoji rendering with letterSpacing

\- 🌸 Fixed incorrect screen scaling after specifying size during App export

\- Fixed outside border shadow offsets on iPhones

\- Fixed position offsets when double-clicking rotated, centered text to edit it

\- Fixed duplicate Polygon coordinates in curve mode causing invalid paths and motion path failures

\- Fixed zIndex occasionally not taking effect

\- Fixed errors with empty stroke or fill arrays

#### 🌿 Improvements

\- 🌸 Improved rendering of single shadows without spread, including editor handle shadows

\- 🌸 Improved outside stroke performance and sharpness

\- 🌸 Added [exporting valid App content](../reference/UI/export.md#export), removing the restriction to the current resolution

\- Reduced Image creation overhead

#### 🌷 Thanks for the Feedback

[@johnnhan](https://github.com/johnnhan) [@mozbia](https://github.com/mozbia) [@Xdy1579883916](https://github.com/Xdy1579883916) [@18398773590](https://github.com/18398773590) [@HangChengJian](https://github.com/HangChengJian) [@Chocoer](https://github.com/Chocoer) [@bedphp](https://github.com/bedphp) @王进元 @测试用户

## 2025 / 05 / 12

> v1.6.2

#### 🍇 Community

\- 🌸 [Spin Hero](https://www.leaferjs.com/ui/guide/install/ui/miniapp/start.html#%E9%87%87%E7%94%A8-uniapp-%E5%AE%9E%E7%8E%B0%E7%9A%84%E5%8E%9F%E7%94%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E6%A1%88%E4%BE%8B) <badge>What's for Lunch? Spin to Decide—Customizable</badge> @王志强

#### 🌱 New Features

\- 🌸 Added Image.[placeholderColor](../reference/display/Image.md#placeholdercolor-string) for a placeholder background color

\- 🌸 Added Text.[placeholder](../reference/display/Text.md#placeholder-string) for placeholder text, with color set by [placeholderColor](../reference/display/Text.md#placeholder-string)

\- 🌸 Added the export [clip](../reference/UI/export.md#裁剪元素后导出) parameter to crop relative to an element's render region

#### 🪲 Fixes

\- Fixed middle handle dragging when lockRatio is corner

\- Fixed a newline remaining after all text is deleted

#### 🌿 Improvements

\- Improved global opacity update performance during initial rendering

#### 🌷 Thanks for the Feedback

[@Xdy1579883916](https://github.com/Xdy1579883916) [@HangChengJian](https://github.com/HangChengJian) @BO @测试用户

## 2025 / 04 / 30

> v1.6.1

#### 🌱 New Features

\- 🌸 Improved documentation for the full [`leafer`](../guide/install/leafer/start.md) npm package, including [subpackage import](../guide/install/leafer/start.md#import-子包) notes

\- Added a [solution](../guide/problem/index.md#小程序交互事件偶尔失效) for intermittent interaction event failures in Mini Programs

#### 🪲 Fixes

\- Fixed delayed App destruction errors and added a test case

\- Fixed mobile pinch zoom triggering LONG_PRESS

#### 🌷 Thanks for the Feedback

@dev_chen @ozar @军杨 @NinJa

## 2025 / 04 / 29

> v1.6.0

#### 🍇 Community

\- 🌸 Added the full [`leafer`](../guide/install/leafer/start.md) npm package, automatically installing `leafer-ui` and all `leafer-in/*` plugins

\- 🌸 [DeepWiki](https://deepwiki.com/leaferjs/leafer-ui) <badge>Ask Questions with AI</badge>

\- 🌸 [4oGen AI](https://4oimage.site/) <badge>High-Quality AI Image Generation</badge> @sunboy

\- 🌸 [Icon Workshop](https://www.u-tools.cn/plugins/detail/%E5%9B%BE%E6%A0%87%E5%B7%A5%E5%9D%8A/) <badge>Your Custom Icon Specialist</badge> @散装程序员

\- 🌸 [Light and Shadow Calendar](https://frameelf.com/calendar) <badge>Create Beautiful Custom Calendars</badge> @ozar

#### 🌱 New Features

\- 🌸 Added Text.[boxStyle](../reference/display/Text.md#boxstyle-ibackgroundboxstyle) to directly style the text background box

\- 🌸 Added [dim](../reference/UI/dim.md) / [dimskip](../reference/UI/dim.md) to emphasize subjects and fade other elements, useful for product breakdowns and similar presentations

\- 🌸 Added [config.pixelSnap](../reference/config/app/base.md#pixelsnap-boolean) to align with physical pixels and prevent blurred centered lines, images, and other elements

\- Added [config.pointSnap](../reference/config/app/base.md#pointsnap-boolean) to align with logical pixels and round coordinates during dragging

\- Added [config.pointer.snap](../reference/config/app/pointer.md#pointer-snap-boolean) to round interaction event coordinates and avoid fractional values

\- 🌸 Added [config.wheel.posDeltaSpeed](../reference/config/app/wheel.md#wheel-posdeltaspeed-number) to control positive-delta scrolling speed; negative values reverse direction

\- Added [config.wheel.negDeltaSpeed](../reference/config/app/wheel.md#wheel-negdeltaspeed-number) to control negative-delta scrolling speed; negative values reverse direction

\- Added the image fill [changeful](../reference/UI/paint/image.md#changeful-boolean) option to reduce overhead for frequently changing URLs, such as game sprites and animated images

\- Added Text.[isOverflow](../reference/display/Text.md#isoverflow-boolean) to detect whether text exceeds boxBounds

\- Added the editor's cached merged configuration [mergedConfig](../plugin/in/editor/index.md#mergedconfig-ieditorconfig)

\- 🌸 Added Debug.[showBounds](../reference/debug/basic.md#显示元素包围盒) to visualize element render bounds and hit regions.

#### 🪲 Fixes

\- 🌸 Fixed out-of-memory errors from frequent resizing in Android Mini Programs

\- 🌸 Fixed aspect ratio constraints being broken when combined with editor size limits

\- 🌸 Fixed multiline text height not increasing automatically after resizing text width

\- Fixed auto-sized centered text jumping on its first resize

\- Fixed element dragging triggering LONG_PRESS

\- Fixed automatic width not working in deeply nested auto layouts

\- Fixed occasional delays in alignment between the editor box and elements

#### 🌿 Improvements

\- 🌸 Improved the editor's [mask](../plugin/in/editor/config/style.md#mask-string-boolean) translucent overlay to follow element shapes for cropping, screenshots, and similar uses

\- Improved editor and partial rendering performance

\- 🌸 App mode now controls render frames centrally and renders child Leafer layers in order, replacing independent control

\- Image elements no longer regenerate patterns frequently during resizing

\- Text elements now expose actual content dimensions through [content bounds](../reference/display/Text.md#获取-content-包围盒)

\- 🌸 Improved Debug.[showRepaint](../reference/debug/basic.md#显示重绘区域) to make changed partial rendering regions easier to identify

#### 🌷 Thanks for the Feedback

[@xhq2025](https://github.com/xhq2025) [@bedphp](https://github.com/bedphp) [@johnnhan](https://github.com/johnnhan) [@跃升](https://www.zhihu.com/people/wang-xue-jun-78-2) @Y @xiaou @hhzzcc @dev_chen @ozar @索鸟 @beyond @Jerry @流云思水

## 2025 / 04 / 03

> v1.5.3

#### 🌱 New Features

\- 🌸 Added the editor's [beforeSelect](../plugin/in/editor/config/event.md#beforeselect-ieditorbeforeselect) hook to modify selection data

#### 🪲 Fixes

\- Fixed locked elements being unable to be selected again

#### 🌷 Thanks for the Feedback

@李维亮

## 2025 / 03 / 31

> v1.5.2

#### 🌱 New Features

\- 🌸 The size parameter for [image export](../reference/UI/export.md#export) and [image fills](../reference/UI/paint/image.md#size-number-ioptionsizedata) now accepts only width or height, preserving the aspect ratio for the other dimension

\- 🌸 Added editor hooks [beforeMove](../plugin/in/editor/config/event.md#beforemove-ieditorbeforemove), [beforeScale](../plugin/in/editor/config/event.md#beforescale-ieditorbeforescale), [beforeRotate](../plugin/in/editor/config/event.md#beforerotate-ieditorbeforerotate), and others to modify operation data

\- 🌸 Added the [skew](../plugin/in/editor/config/style.md#point-iboxinputdata-iboxinputdata) editor handle type, allowing middle handles to skew elements

\- Added the editor's [multipleSelect](../plugin/in/editor/config/select.md#multipleselect-boolean) toggle

\- The width / height properties now directly return actual dimensions for Box, Group, Text, and other elements

\- Added 'under-delete' to [textDecoration](../reference/display/Text.md#textdecoration-itextdecoration) for combined underline and strikethrough

\- [textDecoration](../reference/display/Text.md#textdecoration-itextdecoration) now supports underline colors: `{type: 'under', color: 'red'}`

#### 🪲 Fixes

\- 🌸 Fixed dashOffset interference between intersecting dashed lines [#398](https://github.com/leaferjs/leafer-ui/issues/398)

\- 🌸 Fixed incorrect dragging calculations for Text with padding [#403](https://github.com/leaferjs/leafer-ui/issues/403)

\- 🌸 Fixed unexpected child behavior with Flow authHeight [#Issue](https://www.zhihu.com/question/1888507312550942686/answer/1888523770962092757)

\- Fixed unexpected JSON exports for properties with object defaults, such as data

\- Fixed the filter plugin not working

\- Fixed looping issues when applying rounded corners to non-polyline paths

#### 🌷 Thanks for the Feedback

[@ZackFair5185034](https://github.com/ZackFair5185034) [@Xdy1579883916](https://github.com/leaferjs/leafer-ui/issues/403) [@xingzheng7](https://github.com/xingzheng7) @goosen @hhzzcc @Y @江万江 @毛豆花生 @Ethan @Bob.Chen @索鸟

## 2025 / 03 / 24

> v1.5.1

<!-- #### 2025 / 03 / 22

v1.5.0 -->

#### 🍇 Community

\- 🌸 Updated extensive documentation and examples, with online example debugging to help beginners learn LeaferJS 🎉🎉🎉

\- 🌸 [Qu Design Mini Program Adds GIF Editing and Generation: The First LeaferJS Animated Image Product](https://www.leaferjs.com/ui/guide/install/ui/miniapp/start.html#%E9%87%87%E7%94%A8%E5%B0%8F%E7%A8%8B%E5%BA%8F-web-view-%E7%BB%84%E4%BB%B6%E5%AE%9E%E7%8E%B0%E7%9A%84%E6%A1%88%E4%BE%8B) @BO

\- 🌸 [Checkerboard Example Code](https://github.com/leaferjs/leafer-ui/blob/main/contributor/code/Checkerboard.ts) [@崮生](https://github.com/2234839)

#### 🌱 New Features

\- 🌸 Added the [resize-rotate](../plugin/in/editor/config/style.md#point-iboxinputdata-iboxinputdata) editor handle type for simultaneous rotation and scaling

\- 🌸 Added the editor's [selectedStyle](../plugin/in/editor/config/style.md#selectedstyle-ipathinputdata) option, separate from hoverStyle

\- 🌸 Elements now directly support [editConfig](../reference/UI/editable.md#editconfig-ieditorconfig), [editOuter](../reference/UI/editable.md#editconfig-ieditorconfig), and [editInner](../reference/UI/editable.md#editconfig-ieditorconfig), including JSON export

\- 🌸 Editor handles now support editConfig for [resizing fonts with handles and controlling text dimensions with borders](../plugin/in/editor/config/style.md#拖拽控制点修改字体大小-拖拽边框控制文本宽高)

\- 🌸 Added [syncExport()](../reference/UI/export.md) for synchronous export

\- Added before events for most graphics editor operations

\- The editor can now hide [editBox](../plugin/in/editor/config/select.md#editbox-boolean) for selection-only use cases such as mind maps

\- Element static methods [addAttr()](../reference/UI/custom/changeAttr.md) and [changeAttr()](../reference/UI/custom/changeAttr.md) now support functions for default property values

\- Added a [custom asynchronous task example](../reference/resource/Resource.md#添加一个自定义异步任务); image export waits for these tasks to complete

#### 🪲 Fixes

\- 🌸 Fixed unexpected multiple line breaks in the text editor [#390](https://github.com/leaferjs/leafer-ui/issues/390)

\- Fixed [Pen](../reference/display/Pen.md).drawPoints() parameter types not accepting IPointData[] [#387](https://github.com/leaferjs/leafer-ui/issues/387)

\- 🌸 Fixed abnormal subsequent zooming after zoom('fit') [#385](https://github.com/leaferjs/leafer-ui/issues/385)

\- Fixed the input caret growing after all editable text is deleted [#384](https://github.com/leaferjs/leafer-ui/issues/384)

\- 🌸 Fixed incorrect zooming when the engine's scaleY is negative [#378](https://github.com/leaferjs/leafer-ui/issues/378)

\- Fixed locked element constraints [#374](https://github.com/leaferjs/leafer-ui/issues/374)

\- Fixed repeated swapping of arrow styles failing [#373](https://github.com/leaferjs/leafer-ui/issues/373)

\- 🌸 Fixed motion path behavior with loop set to false

\- Fixed unexpected overflow when text wrapping is disabled

\- 🌸 Fixed auto-layout multiline alignment excluding row gaps

\- 🌸 Fixed continuous memory growth when stretching images in WeChat

\- Fixed occasional offsets when repeatedly mirroring multiple straight lines

\- Fixed pixelRatio updates in internal Canvas resize listeners

#### 🌿 Improvements

\- 🌸 Improved editor rotation snapping

\- Linked middle editor handles to hideOnSmall logic and improved their behavior

\- 🌸 Elements not added to a Leafer can now be exported directly

\- Improved reference handling in clone()

#### 🌷 Thanks for the Feedback

[@QmagicianEX](https://github.com/QmagicianEX) [@johnnhan](https://github.com/johnnhan) [@youyeke](https://github.com/youyeke) [@PineSongCN](https://github.com/PineSongCN) [@sufangyu](https://github.com/leaferjs/leafer-ui/issues/373) [@Xdy1579883916](https://github.com/Xdy1579883916) [@nbgzc](https://github.com/nbgzc) [@Xdy1579883916](https://github.com/Xdy1579883916) [@瓜尔佳子夜](https://www.zhihu.com/people/gua-er-jia-zi-ye) [@skywalker512](https://github.com/skywalker512) @哟 @bulabala @杨凯 @胡春东 @南 @第一生产力 @蘑菇君 @xiaou @BO @Ethan @黄某人 @伍超 @毛豆花生 @do

## 2025 / 02 / 24

> v1.4.2

#### 🍇 Community

\- 🌸 [Tetris Game](https://bgyh2003.github.io/tetris_page/) [@小唐](https://github.com/bgyh2003)

\- 🌸 [luminous Online Drawing Board](https://luminous.xjq.icu/) [@xjq7](https://github.com/xjq7)

#### 🌱 New Features

\- 🌸 [Graphics editor](../plugin/in/editor/index.md) resize handles now support [dragBounds](../reference/UI/dragBounds.md) to constrain dragging

\- 🌸 The [view control](../plugin/in/view/index.md) plugin's [zoom()](../plugin/in/view/index.md) now supports animation transition parameters

\- 🌸 Added [resource management](../reference/resource/Resource.md) for preloading images and converting original image or canvas objects into URLs

\- 🌸 Added the [custom filter](../plugin/in/filter/index.md) plugin; currently supports custom filters, with official standard filters planned

#### 🪲 Fixes

\- 🌸 Fixed shadow rendering in some Apple browsers

\- 🌸 Fixed spikes on Line polylines with large cornerRadius values

\- 🌸 [pick()](../reference/UI/pick.md) and [simulated interactions](../reference/event/simulation.md) now update layout promptly

\- Fixed resizing errors when selecting multiple horizontal lines with no height

#### 🌷 Thanks for the Feedback

[@ysyes](https://github.com/ysyes) [@bgyh2003](https://github.com/xixiaa) [@xixiaa](https://github.com/xixiaa) @hhzzcc @ozar @流云思水 @伍超 @毛豆花生 @黄某人 @表单设计 @do @王进元

## 2025 / 01 / 26

> v1.4.0

#### 🍇 Community

\- 🌸 [Screenshot Tool Plus](https://www.u.tools/plugins/detail/%E6%88%AA%E5%9B%BE%E5%B7%A5%E5%85%B7%20Plus/) <badge>All-in-One Screenshot and Beautification Plugin</badge> @xiaou

\- 🌸 [leafer-x-spine](https://www.npmjs.com/package/leafer-x-spine) <badge>Skeletal Animation Plugin</badge> [@小羽](https://github.com/sulgweb)

\- 🌸 [Snake Game](https://yh4922.github.io/leafer-greedy-snake/) @杨 🐑🐑

\- 🌸 [Interactive Courseware for Informatics Fundamentals](http://cqyc.com:8888/files/grass/index.html) @zhk

#### 🌱 New Features

\- 🌸 [setTransform()](../reference/UI/transform.md#关键方法), [transform()](../reference/UI/transform.md#关键方法), [scaleOf()](../reference/UI/scale.md#关键方法), [rotateOf()](../reference/UI/rotation.md#关键方法), [skewOf()](../reference/UI/skew.md#关键方法), [transformWorld()](../reference/UI/transform.md#关键方法), [scaleOfWorld()](../reference/UI/scale.md#关键方法), [rotateOfWorld()](../reference/UI/rotation.md#关键方法), [skewOfWorld()](../reference/UI/skew.md#关键方法), [flip()](../reference/UI/flip.md), and related methods now support animation transition parameters

#### 🪲 Fixes

\- 🌸 Fixed leave events not firing when leaving the canvas

\- 🌸 Fixed unexpected behavior when both text alignment and strikethrough are used together

\- 🌸 Fixed layout not updating after changing the [flow](/plugin/in/flow/#flow-boolean-iflowtype) type

\- Fixed unchanged browser BMP headers during base64 export

\- Fixed a canvas resize listener remaining after destroying a fixed-size engine

#### 🌿 Improvements

\- 🌸 Npm packages now default to minified bundles with source maps for better debugging

\- 🌸 leafer-ui subpackage dependencies now use workspace:\* to resolve matching versions automatically

#### 🌷 Thanks for the Feedback

[@xingzheng7](https://github.com/xingzheng7) [@wzjiscode](https://github.com/wzjiscode) [@colinyao](https://github.com/colinyao) @Ethan @钮钴禄丶葛

## 2025 / 01 / 20

> v1.3.3

#### 🍇 Community

\- 🌸 [Border Watermark Sprite](https://frameelf.com) <badge>Quickly Add Watermarks to Your Photos</badge> @ozar

\- 🌸 Skeletal animation plugin completed, awaiting release [@小羽](https://github.com/sulgweb)

#### 🌱 New Features

\- 🌸 Added the image export [padding](../reference/UI/export.md) parameter

\- 🌸 Added BMP image export where supported by the platform

#### 🪲 Fixes

\- 🌸 Fixed incorrect endpoints for even animation loop counts

\- 🌸 Fixed interaction [state](../reference/UI/state/state.md) not propagating to children

\- 🌸 Fixed Box rendering after children move when its dimensions are unspecified

\- Fixed shadow color not working in object form

#### 🌿 Improvements

\- 🌸 Added an example of converting an element's current shape to the [path](../reference/UI/path.md#path-ipathstring-ipathcommanddata) property

\- 🌸 Added an example of changing [origin](../reference/UI/origin.md#origin-ialign-iunitpointdata) / [around](../reference/UI/around.md#around-ialign-iunitpointdata) while preserving position

\- Separated the [element lookup plugin](../plugin/in/find/index.md) dependency from the [graphics editor plugin](../plugin/in/editor/index.md)

#### 🌷 Thanks for the Feedback

[@zhangsh666](https://github.com/zhangsh666) [@gavinkeh](https://github.com/gavinkeh) [@wzjiscode](https://github.com/wzjiscode) [@RJM1996](https://github.com/RJM1996) @BO @xiaou @Ethan @流云思水 @上了理想的当 @理直气壮张宝华

## 2025 / 01 / 09

> v1.3.2

#### 🍇 Community

\- 🌸 [fig2leafer: render Figma files with Leafer](https://fig2leafer.netlify.app) [@jianghanyue](https://github.com/jianghanyue)

\- 🌸 [Music-Reactive Backlit Keyboard](https://canvas.xjq.icu/marching-music) [@xjq7](https://github.com/xjq7)

\- 🌸 [Simulating a Variety of Snowflake Effects](https://canvas.xjq.icu/snowflake) [@xjq7](https://github.com/xjq7)

\- 🌸 [TO NORTH Online Annotation Tool](https://tonorth.netlify.app/) @tonorth.netlify.app

\- 🌸 [A Different Kind of Animated Clock: A Train Clock with React + Leafer](https://juejin.cn/post/7454109404122562597) @火树银花

\- 🌸 [Online Playground with Fast Real-Time Preview (Initial Version)](https://www.leaferjs.com/playground/) [@leafer ](https://github.com/leaferjs)

#### 🌱 New Features

\- 🌸 Added the engine's [grow](../guide/basic/leafer.md#创建自动生长的-leafer) option for [automatically expanding](../reference/config/app/canvas.md#自动生长) canvases that fit actual content

\- 🌸 Text.[textAlign](../reference/display/Text.md#textalign-itextalign) now supports 'both' to force justification

\- 🌸 Individual keyframes in [animation](../reference/UI/animation.md) and other animation parameters now support independent loop and swing counts

\- The swing animation option now supports a repeat count, counting each arrival at to as one swing

\- Element [animation](../reference/UI/animation.md) now supports multiple overlapping animations

#### 🪲 Fixes

\- 🌸 Fixed locked elements still entering editing on double-click

#### 🌿 Improvements

\- 🌸 Transition methods now interrupt animation only when their animated styles conflict

\- 🌸 Preserved the original Image object as Platform.origin.Image to prevent global overrides from breaking image display

#### 🌷 Thanks for the Feedback

@BO @周明 @王进元

## 2025 / 01 / 06

> v1.3.1

:::tip Upgrade Instructions

To let the core serve as a smaller foundation for other frameworks, element lookup and export have moved to the [element lookup](../plugin/in/find/index.md) and [element export](../plugin/in/export/index.md) plugins. Alternatively, install [leafer-game](../guide/install/game/start.md) or [leafer-editor](../guide/install/editor/start.md), which include these plugins.

This round of core package size adjustments is complete; no major changes are expected soon.

:::

#### 🍇 Community

\- 🌸 [Qu Design: PS Posters, Avatars, Collages, and Logos (Belated Addition)](https://www.leaferjs.com/ui/guide/install/ui/miniapp/start.html#%E9%87%87%E7%94%A8%E5%B0%8F%E7%A8%8B%E5%BA%8F-web-view-%E7%BB%84%E4%BB%B6%E5%AE%9E%E7%8E%B0%E7%9A%84%E6%A1%88%E4%BE%8B) @BO

\- 🌸 [Creative Stickers: DIY Fun WeChat Stickers (Belated Addition)](https://www.leaferjs.com/ui/guide/install/ui/miniapp/start.html#%E9%87%87%E7%94%A8-uniapp-%E5%AE%9E%E7%8E%B0%E7%9A%84%E5%8E%9F%E7%94%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E6%A1%88%E4%BE%8B) @goosen

#### 🌱 New Features

\- 🌸 Added [typewriter](../reference/display/Text.md#打字机动画) / [text deletion](../reference/display/Text.md#删除文字动画) animations to Text; simply animate the text property

\- 🌸 Added Animate.[style](../plugin/in/animate/index.md#style-iuiinputdata) to access styles at the current animation state

\- 🌸 Animate's initialization [target](../plugin/in/animate/index.md#target-ui-object) now accepts plain objects.

#### 🌿 Improvements

\- 🌸 Moved find() / export() into plugins; the console provides installation guidance when they are missing

\- 🌸 The set() method now ignores invalid input

#### 🌷 Thanks for the Feedback

@火树银花 @BO

## 2024 / 12 / 31

> v1.2.2

#### 🍇 Community

\- 🌸 Continued improving documentation usability and redesigned the getting-started tutorials

#### 🪲 Fixes

\- 🌸 Fixed Mini Programs requiring a manual trigger for the initial render

\- 🌸 Fixed initial zoom configuration not working with the design viewport type

\- 🌸 Fixed position drift when transforming multiple selected Rect elements with origin 'center'

\- Fixed errors when deselecting elements while handling keyboard-down events

#### 🌿 Improvements

\- 🌸 Fixed [Canvas](../reference/display/Canvas.md) resizing being slower than native resizing and added the [safeResize](../reference/display/Canvas.md#saferesize-boolean) toggle

#### 🌷 Thanks for the Feedback

[@bgyh2003](https://github.com/bgyh2003) [@1L2018](https://github.com/1L2018) @小唐 @赵 @何苦傲世 @- @自来也

## 2024 / 12 / 26

> v1.2.1

:::tip Upgrade Instructions

1. To reduce core size and support more scenarios, [view zooming and panning](../guide/advanced/viewport.md) have moved into the **viewport plugin**. Install and import the [viewport plugin](../plugin/in/viewport/index.md), or use [leafer-editor](../guide/install/editor/start.md), which includes it.

2. Replace RenderEvent.NEXT listeners with [nextRender()](../reference/UI/nextRender.md) or [Platform.requestRender()](../reference/event/basic/Render.md#请求渲染-动画帧).

3. The [graphics editor](../plugin/in/editor/index.md#通过-script-标签引入) and [animation](../plugin/in/animate/index.md#通过-script-标签引入) plugins now require explicit imports of the [resize](../plugin/in/resize/index.md) and [color](../plugin/in/color/index.md) plugins; the console will issue warnings.
   :::

#### 🍇 Community

\- 🌸 [LeaferJS High-Performance Canvas Engine](https://www.bilibili.com/video/BV1jFkbYREB3/) @前端刘小灰

\- 🌸 Improved documentation for App creation and viewport interactions, and added App scenario examples to engine configuration

#### 🌱 New Features

\- 🌸 [config.move.scroll](../reference/config/app/move.md#move-scroll-boolean-x-y-limit-x-limit-y-limit) now supports horizontal-only or vertical-only scrolling

\- 🌸 [config.move.dragAnimate](../reference/config/app/move.md#move-draganimate-boolean) now provides smoother page scrolling inertia on mobile

\- 🌸 [config.move.dragOut](../reference/config/app/move.md#move-dragout-boolean-number) now accepts a number specifying the edge distance in pixels that triggers automatic panning

\- Added sync to Leafer.[forceRender()](../reference/display/Leafer.md#forcerender-bounds-iboundsdata-sync-boolean) for immediate synchronous rendering

#### 🪲 Fixes

\- 🌸 Fixed leafer.zoom('fit', 0) not producing zero margins; previously [0] was required

\- 🌸 Fixed inner shadows not covering children in Box elements with overflow 'hide'

\- Fixed parent Box overflow failing when a mask element has visible set to false

\- Fixed flowAlign errors when a child has visible set to 0

#### 🌿 Improvements

\- 🌸 Moved [view zooming and panning](../guide/advanced/viewport.md) into the [viewport plugin](../plugin/in/viewport/index.md); the default is now the [block scene type](../reference/config/app/type.md#block-场景类型), and the [context menu](../reference/config/app/pointer.md#pointer-preventdefaultmenu-boolean) is no longer prevented.

\- 🌸 Partial rendering is now enabled for the editor's sky layer; use the [partial rendering options](../guide/advanced/partRender.md) to disable it.

\- 🌸 Replaced continuous render frame listening with on-demand listeners to reduce overhead

\- Destroyed elements can no longer be added; a console warning is shown

#### 🌷 Thanks for the Feedback

@懒画作者 @南 @子凡 @周明 @李维亮 @Jerry

## 2024 / 12 / 07

> v1.1.0

#### 🍇 Community

\- 🌸 [leafer-x-guide-line](http://afdian.com/item/d2f62a74b13611ef99b75254001e7c00) <badge>Snap Guide Plugin</badge> [@毛豆花生](http://afdian.com/a/huaisheng)

\- 🌸 [leafer-x-path-editor](https://www.npmjs.com/package/leafer-x-path-editor) <badge>Path Editor Plugin</badge> [@xjq7](https://github.com/xjq7)

\- 🌸 [leafer-x-snap](https://www.npmjs.com/package/leafer-x-snap) <badge>Snapping Plugin</badge> [@tuntun](https://github.com/tuntun0609)

\- 🌸 [LeaferJS: An Impressive Open-Source HTML5 Canvas 2D Project...](https://mp.weixin.qq.com/s/CWixEL03ARY3gsbkrWvGew) @小华同学 ai

\- 🌸 [LeaferJS: Vertically Center and Scale an Artboard as Viewport Width Changes](https://juejin.cn/post/7443093138922389514) @前端雾恋

\- 🌸 [LeaferJS: Add Elements Vertically Centered on an Artboard](https://mp.weixin.qq.com/s/pdGFZUbbTgqU70U95z1LRg) @前端雾恋

#### 🌱 New Features

\- 🌸 Text now supports [counting animations](../reference/display/Text.md#文本-count-动画); pass a number to text

\- 🌸 Added [animation transition parameters](../reference/UI/position.md#move-addx-number-ipointdata-addy-0-transition-itranstion) to element move()

\- 🌸 Added [animation transition parameters](../reference/UI/data.md#set-data-iuiinputdata-transition-itranstion) to element set()

\- Added [IRobotAnimation](/plugin/in/robot/#actions-irobotactions) to Robot.actions for independent loop / FPS settings

\- Added [motionPrecision](../reference/UI/motionPath.md#motionprecision-number) to control motion path precision

\- Added the editor's [textEditor](../plugin/in/editor/config/innerEditor.md) / [pathEditor](../plugin/in/editor/config/innerEditor.md) configuration objects for customizable and chainable inner editor extensions

#### 🪲 Fixes

\- Fixed dashed arrow rendering

\- Fixed motion path precision

\- Fixed Robot.loop not taking effect when false

#### 🌷 Thanks for the Feedback

[@sperains](https://github.com/sperains) [@Ronbb](https://github.com/Ronbb) [@xjq7](https://github.com/xjq7) @Max @火树银花

## 2024 / 11 / 26

> v1.0.10

#### 🍊 Blog

[LeaferJS Launches Its Community: Aiming for Vue-Like Global Adoption and 10 Million+ Developers](../blog/2024-11-20.md)

#### 🍇 Community

\- 🌸 [Initial Figma-to-Leafer Element Conversion](https://figrender-leafer.netlify.app) 🎉🎉🎉 (by [@jianghanyue](https://github.com/jianghanyue))

\- 🌸 [leafer-x-dot-matrix](https://www.npmjs.com/package/leafer-x-dot-matrix): dot grid background plugin 🎉🎉🎉 (by [@tuntun](https://github.com/tuntun0609))

\- 🌸 [[Open Source] An Easy-to-Use Canvas Engine with a Fresh Development Experience, AI Drawing, and UI Generation](https://mp.weixin.qq.com/s/KyQrgMDlzkKOEIY7k0VLcQ) @一飞开源

\- 🌸 [Why I Replaced Fabric.js with LeaferJS](https://juejin.cn/post/7440830008123310132) @前端雾恋

\- 🌸 [Basic Usage of LeaferJS Elements](https://juejin.cn/post/7440830008123310132) @前端雾恋

#### 🌱 New Features

\- 🌸 Added the [clipping-path](../reference/UI/mask.md) mask type for high-performance clipping path masks.

\- 🌸 Added the [grayscale](../reference/UI/mask.md) mask type for grayscale (luminance) masks.

#### 🪲 Fixes

\- Fixed view errors in Mini Programs

\- 🌸 Fixed semi-transparent graphics with both fill and stroke differing from Figma's rendering

\- 🌸 Fixed editor handle offset settings not resetting when switching edit tools

\- Zero canvas width / height now produces a warning instead of an error, allowing execution to continue

\- Fixed older leafer-editor installation issues (resolved since v1.0.9)

\- Fixed continuous rendering after selection when the App's view is a canvas

\- Fixed text edit boxes not following browser scrolling when the App's view is a canvas

\- 🌸 Fixed component registration updates failing under HMR with duplicate-component warnings

#### 🌿 Improvements

\- 🌸 Text children of a Box with textBox can now be edited directly without editable

\- 🌸 Double-clicking Group / Box elements with inner edit tools now opens those tools directly

\- Added helpful errors when creating unregistered elements

\- Added a default value for lockRatio

#### 🌷 Thanks for the Feedback

[@前端西瓜哥](https://github.com/F-star) [@jianghanyue](https://github.com/jianghanyue) [@Ronbb](https://github.com/Ronbb) [@bran-nie](https://github.com/bran-nie) [@qing-yu-an](https://github.com/qing-yu-an) @Max @伍超 @吞吞 @黄某人 @do @SaltedFish @吴下阿蒙丶 @小白杨

## 2024 / 11 / 07

> v1.0.9

#### 🍊 Blog

[LeaferJS at an AI Competition: Million-Follower Creator Xiaohua Wins with a Hilarious Entry](../blog/2024-11-06.md)

#### 🌱 New Features

\- Changed plugin core dependencies to peerDependencies to prevent duplicate core packages

#### 🪲 Fixes

\- Removed leftover console logs in special cases; automatic detection is planned

#### 🌷 Thanks for the Feedback

[@Ronbb](https://github.com/Ronbb) [@kooriookami](https://github.com/kooriookami)

## 2024 / 11 / 05

> v1.0.8

#### 🍍 Community

\- 🌸 **[Drawing Board Built with Leafer + Vue 3](https://github.com/WHSnhcZDYRZC/drawingBoard)** [@WHSnhcZDYRZC](https://github.com/WHSnhcZDYRZC)

#### 🌱 New Features

\- 🌸 Released the [leafer-game](../guide/install/game/start.md) game development package with commonly used plugins 🎉🎉🎉

\- 🌸 Element [getPathString()](../reference/UI/getPathString.md) now supports specifying decimal precision

\- Added the image fill optimization toggle [fill.sync](../reference/UI/paint/image.md#sync-boolean) to keep images sharp during scaling

#### 🪲 Fixes

\- Fixed destruction errors in leafer-editor when elements are selected [#239](https://github.com/leaferjs/leafer-ui/issues/239)

\- Fixed Text editing not activating when moveable is false [#237](https://github.com/leaferjs/leafer-ui/issues/237)

\- Fixed wx.createOffscreenCanvas() compatibility in WeChat Mini Games

\- Fixed shadows for transparent images using blob URLs

#### 🌷 Thanks for the Feedback

[@Ronbb](https://github.com/Ronbb) [@MellowCo](https://github.com/MellowCo) @黄某人 @TDAD @9kg @蓝色

## 2024 / 10 / 23

> v1.0.7

#### 🍊 Official Plugins

\- 🌸 **[Motion Path plugin](../plugin/in/motion-path/index.md) officially released** 🎉🎉🎉

#### 🌱 New Features

\- 🌸 Shadows / inner shadows now support animated transitions

#### 🌿 Improvements

\- Groups not added to the page now support find() and pick()

#### 🌷 Thanks for the Feedback

[@kooriookami](https://github.com/kooriookami) [@stitch007](https://github.com/stitch007) @glk

## 2024 / 10 / 20

> v1.0.6

#### 🍍 Community

\- 🌸 **[Minesweeper Game](https://canvas.xjq.icu/minesweeper)** [@xjq7](https://github.com/xjq7)

\- 🌸 **[Creative Sticker Maker](https://www.leaferjs.com/ui/guide/install/ui/miniapp/start.html#%E9%87%87%E7%94%A8-uniapp-%E5%AE%9E%E7%8E%B0%E7%9A%84%E5%8E%9F%E7%94%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E6%A1%88%E4%BE%8B)** <badge>DIY Fun WeChat Stickers</badge> @goosen

#### 🌱 New Features

\- 🌸 Group.add(), addAt(), addBefore(), and addAfter() now accept arrays of elements

\- The points property of Line / Polygon and path drawPoints() now supports arrays of point objects for better readability

\- Path.path now supports arrays of path command objects for better readability

#### 🪲 Fixes

\- Fixed the matrix option not taking effect in Image, Canvas, and Leafer JSON exports

\- Fixed Canvas resizing errors under certain conditions

\- Fixed Editor destruction errors under certain conditions

#### 🌿 Improvements

\- Improved Box / Canvas drawAfterFill rendering

#### 🌷 Thanks for the Feedback

[@daLeiStrive](https://github.com/daLeiStrive) [@kooriookami](https://github.com/kooriookami) [@zhangsai521314](https://github.com/zhangsai521314) [@leidao](https://github.com/leidao) [@yurande](https://github.com/yurande) @岁月 @黄某人 @测试用户 @goosen

## 2024 / 10 / 10

> v1.0.5

#### 🍍 Community

\- 🌸 **[leafer-vue](https://github.com/FliPPeDround/leafer-vue)** component-based development framework released 🎉🎉🎉 (by [@FliPPeDround](https://github.com/FliPPeDround))

#### 🌱 New Features

\- 🌸 The graphics editor now supports selecting elements across multiple Leafer layers

\- 🌸 With multiple elements selected, the editor's [element](../plugin/in/editor/index.md#element-ui) properties and methods can now directly move and adjust the edit box

\- Group.[add()](../guide/basic/display.md#使用-tag) now accepts JSON to create elements

\- Group.[remove()](../guide/basic/remove.md#条件移除) now accepts conditions to remove matching elements

\- 🌸 Added Box.[textBox](../reference/display/Box.md#textbox-boolean) to edit [editable](../reference/UI/editable.md) child text by double-clicking the Box in the editor

\- Added Text.[autoSizeAlign](../reference/display/Text.md#autosizealign-boolean) to control starting-coordinate alignment when text has alignment but no explicit dimensions

\- Added [touch.preventDefault](../reference/config/app/touch.md) for flexible mobile touch interaction control

\- Added [multiTouch.disabled](../reference/config/app/multiTouch.md) to disable zoom / pan / rotation events generated by multitouch

#### 🪲 Fixes

\- 🌸 Fixed curved [arrow elements](/plugin/in/arrow/) drifting when resized very small in the editor

\- 🌸 Fixed multiple selections not triggering [drag.enter](../reference/event/ui/Drag.md) and [drop](../reference/event/ui/Drop.md) events

\- Fixed the move cursor not appearing for multiple selections

\- Fixed onCreate errors in the custom edit tool example

\- Fixed app.editor registering interaction listeners twice during multiple selection

\- Fixed initial [event](../plugin/in/animate/index.md#event-ianimateevents) listeners not working for [animation](../reference/UI/animation.md)

\- 🌸 Fixed child animations not rendering while a Box background image is still loading

\- Fixed events passing through Box elements unexpectedly

\- Fixed inaccurate Box bounds when only width or height is specified, causing child position errors

\- Fixed Text with only width or height and padding displaying incorrectly inside a Box

\- Fixed inaccurate Flow layout with only width or height and padding

\- Fixed incorrect editing positions for aligned text without an explicit width

#### 🌿 Improvements

\- [Box](../reference/display/Box.md) / [Frame](../reference/display/Frame.md) no longer support [ungrouping](../plugin/in/editor/index.md#ungroup-ui) to prevent issues; use Group for grouping / ungrouping

#### 🌷 Thanks for the Feedback

[@leidao](https://github.com/leidao) [@ZhuFaRuHuan](https://github.com/ZhuFaRuHuan) [@yy8z7](https://github.com/yy8z7) [@maxfrees](https://github.com/maxfrees) [@i255979](https://github.com/i255979) [@fundgao](https://github.com/fundgao) @岁月 @ozar @周明 @xiaou @黄某人 @9kg @江万江 @风之影 @BO @Curapica

## 2024 / 09 / 25

> v1.0.4

#### 🌱 New Features

🌸 **[create-leafer](../create/leafer.md) CLI released** 🎉🎉🎉

Quickly create Leafer projects such as Vue + Leafer, update versions, and manage or develop plugins

Developed and maintained by LeaferJS community member [@214L](https://github.com/214L) 👍👍👍

#### 🪲 Fixes

\- Fixed editor resizing drift after mirroring and rotating elements

#### 🌿 Improvements

\- Removed redundant console output

#### 🌷 Thanks for the Feedback

[@RanMaoting](https://github.com/RanMaoting) @云迷

## 2024 / 09 / 20

> v1.0.3

### [Article: LeaferJS Introduces New Animation, State, Transition, and Game Features](../blog/2024-09-20.md)

<br/>

#### 🌱 New Features

\- 🌸 [animate animation plugin](../plugin/in/animate/index.md) released 🎉🎉🎉

\- 🌸 [robot game plugin](../plugin/in/robot/index.md) released 🎉🎉🎉

\- Added element [animation](../reference/UI/animation.md), [transition](../reference/UI/transition.md), and the [animate()](../reference/UI/animate.md) method

\- Added element [state](../reference/UI/state/state.md) for defining a variety of complex states

\- [Box](../reference/display/Box.md) / [Group](../reference/display/Group.md) can now use [button](../reference/UI/state/state.md#button-boolean) to automatically synchronize child interaction states.

\- Added box coordinate methods [getBoxPoint()](../reference/UI/point/index.md#box-坐标) / [getBoxPointByInner](../reference/UI/point/index.md#box-坐标) / [getInnerPointByBox()](../reference/UI/point/index.md#内部坐标) / [getWorldPointByBox()](../reference/UI/point/index.md#box-坐标), and UIEvent.[getBoxPoint](../reference/event/ui/UIEvent.md#转换坐标方法)

\- Added [created](../reference/event/basic/Child.md#仅派发给元素自身的事件) / [mounted](../reference/event/basic/Child.md#仅派发给元素自身的事件) / [unmounted](../reference/event/basic/Child.md#仅派发给元素自身的事件) events, configurable through the initial event object

\- Added clone()'s [data](../reference/UI/clone.md) parameter to override existing data

#### 🌿 Improvements

\- Renamed UIEvent.getPage() / getInner() / getLocal() to [getPagePoint()](../reference/event/ui/UIEvent.md#转换坐标方法) / [getInnerPoint()](../reference/event/ui/UIEvent.md#转换坐标方法) / [getLocalPoint()](../reference/event/ui/UIEvent.md#转换坐标方法), with backward compatibility

\- Changed the [ChildEvent.DESTROY](../reference/event/basic/Child.md#仅派发给元素自身的事件) event name from `child.destroy` to `destroy`

#### 🪲 Fixes

\- Fixed padding calculations for auto-sized Flow elements

\- Fixed SVG images not re-rendering after browser zoom while other elements remained sharp

\- Fixed editing elements / groups whose boxBounds do not start at 0,0

\- Fixed menu_tap on Windows

\- Fixed old graphics remaining after style resets and being partially erased when dragged elements pass over them

#### Product / Game Showcase

[Minesweeper](https://github.com/yh4922/leaferjs-minesweeper) <badge>Minesweeper Game</badge> @杨 🐑🐑

[Lazyva](https://canvas.lazykit.cn) <badge>Online Design Tool with Mobile Support</badge> @ozar

[Simple Design](https://jiandan.link) <badge>Free Online Design and Image Editing</badge> @Ove🚀

[FlyCut](https://github.com/x007xyz/fly-cut) <badge>Online Video Editor</badge> @x007xyz

#### Code Snippets

[Grid Snapping](https://cloudstudio.net/a/21005323573952512?channel=share&sharetype=URL) @Curapica

[Undo / Redo](https://cloudstudio.net/a/21176161805070336?channel=share&sharetype=URL) @(இωஇ)

[Hold Shift to Lock Line Editing Orthogonally](https://cloudstudio.net/a/20803058263158784?channel=share&sharetype=URL) @(இωஇ)

[Ruler Code Example](https://cloudstudio.net/a/21175727747055616?channel=share&sharetype=URL) @(இωஇ)

#### 🌷 Thanks for the Feedback

[@kooriookami](https://github.com/kooriookami) [@Formulaaa](https://github.com/Formulaaa) @xiaou @黄某人 @伊雪冰尘 @BO @岁月 @Curapica @周明 @风之影 @778899 @洋葱

## 2024 / 08 / 06

> v1.0.2

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Added the [block](../reference/config/app/type.md#block-类型) viewport type to integrate with browser pages like regular HTML block elements

\- 🌸 The graphics editor's editSize option now officially supports [font-size](../plugin/in/editor/config/base.md)

\- 🌸 Added WeChat Mini Program examples for [uni-app](../guide/install/ui/miniapp/start.md#其他平台) / [Taro](../guide/install/ui/miniapp/start.md#其他平台), with a solution for [native npm package builds](../guide/install/ui/miniapp/start.md#微信开发工具中使用-npm-包)

\- [HTMLText](../plugin/in/html/index.md) now supports [text editing](../plugin/in/text-editor/index.md)

\- Auto-layout elements without explicit dimensions now support padding

\- Added the [touch](../reference/config/app/touch.md) engine configuration for touchscreen events

\- Added 'auto' to [config.move.drag](../reference/config/app/move.md#move-drag-boolean-auto) to retain element interactions while dragging to pan the whole page

\- Added Leafer.[updateClientBounds()](../reference/display/Leafer.md#updateclientbounds) to manually update the engine's [clientBounds](../reference/display/Leafer.md#clientbounds-iboundsdata)

\- Added Leafer.[getPagePointByClient()](../reference/display/Leafer.md#getpagepointbyclient-clientpoint-iclientpointdata-update-boolean-ipointdata) to convert browser client coordinates into engine coordinates

\- Added element [moveInner()](../reference/UI/transform.md#moveinner-x-number-ipointdata-y-0) for movement in inner coordinates

\- [Canvas](../reference/display/Canvas.md#json) elements now support [JSON](../reference/UI/json.md) export

\- Added the export [size](../reference/UI/export.md#export) option to constrain output dimensions

\- Added [MyImage](../reference/display/Image.md) / [MyPointerEvent](../reference/event/ui/Pointer.md) / [MyDragEvent](../reference/event/ui/Drag.md) aliases for [script tag imports](../guide/install/ui/start.md#通过-script-标签引入) to avoid naming conflicts

#### 🌿 Improvements

\- 🌸 [Pen](../reference/display/Pen.md) path drawing now calls paint() automatically

\- The default canvas [pixelRatio](../reference/display/Canvas.md#pixelratio-number) is now 1, matching Image; it remains configurable [#175](https://github.com/leaferjs/leafer-ui/issues/175)

\- Improved the editor's [lockRatio](../plugin/in/editor/config/control.md) behavior when dragging the four edges

#### 🪲 Fixes

\- 🌸 Fixed flow plugin import errors in Node.js

\- 🌸 Fixed text editor plugin issues in App single-canvas mode

\- Fixed interaction settings interfering between two Apps

\- Fixed text with zero line height being unselectable

\- Fixed rounded Box elements occasionally failing to hide overflow

#### 🪴 Project Showcase

[ShotEasy Online Screenshot Beautification Tool](https://github.com/CH563/image-beautifier) @陈立文

#### 🌷 Thanks for the Feedback

[@kooriookami](https://github.com/kooriookami) [@rojer95](https://github.com/rojer95) [@3400442579](https://github.com/3400442579) [@826327700](https://github.com/826327700) [@AndersenWatson](https://github.com/AndersenWatson) [@wangxiaogang94](https://github.com/wangxiaogang94) [@zzzz-bang](https://github.com/zzzz-bang) [@canbaoSama](https://github.com/canbaoSama) [@Arc-zlz](https://github.com/Arc-zlz) [@howsweetiam](https://github.com/howsweetiam) [@QmagicianEX](https://github.com/QmagicianEX) @BO @风之影 @毛豆花生 @一灯 @小丑的尾巴不见了 @happy @\_Jing

## 2024 / 07 / 20

> v1.0.1 (early access to new features)

#### 🌱 New Features 🎉🎉🎉

\- 🌸 [Text editing plugin](../plugin/in/text-editor/index.md) released 🎉🎉🎉

\- 🌸 Added [iOS Mini Program support](../guide/install/ui/miniapp/start.md#注意), an [App structure example](../guide/install/ui/miniapp/start.md#app-结构-图形编辑器), and [extensions for uni-app and other platforms](../guide/install/ui/miniapp/start.md#在其他平台中使用) 🎉🎉🎉

\- 🌸 Added [app.config.mobile](../reference/config/app/base.md#mobile-boolean) to optimize mobile interactions

\- Added element [event](../reference/UI/on.md) for registering listeners during initialization

\- Added PointerEvent.[multiTouch](../reference/event/ui/Pointer.md#multitouch-boolean) to identify multitouch interactions

\- Added MoveEvent.[moveType](../reference/event/ui/Move.md#movetype-move-drag) to distinguish wheel scrolling from drag-based view movement

\- Added element [flip()](../reference/UI/transform.md#flip-axis-x-y) to mirror / flip elements along world coordinate axes

#### 🪴 Graphics Editor Plugin

\- If you use editSize 'font-size', please postpone upgrading while remaining compatibility work is completed

\- 🌸 Editor handles now support [pointType](../plugin/in/editor/config/style.md#point-iboxinputdata-iboxinputdata) for custom button actions

\- 🌸 Added [widthRange](../reference/UI/editable.md#widthrange-irangesize) and [heightRange](../reference/UI/editable.md#widthrange-irangesize) to constrain element dimensions

\- 🌸 Elements using origin and around can now be mixed, with each used as its rotation point

\- Added [flipable](../plugin/in/editor/config/enable.md#flipable-boolean) to enable or disable element mirroring / flipping

\- Added [flip()](../plugin/in/editor/index.md#flip-axis-x-y) for manually mirroring / flipping elements

\- Added [`'move'`](../plugin/in/editor/config/enable.md) to moveable for moving selected elements with two fingers on mobile

\- Added [`'true'`](../plugin/in/editor/config/style.md#mask-string-boolean) to mask for quickly enabling an editor mask

\- Renamed rotatePoint to [circle](../plugin/in/editor/config/style.md#旋转按钮) (the old option still works), and added [circleMargin](../plugin/in/editor/config/style.md#旋转按钮) and [circleDirection](../plugin/in/editor/config/style.md#旋转按钮)

\- Separated [rotation handles](../plugin/in/editor/config/style.md#旋转按钮) from [buttons](../plugin/in/editor/index.md#buttons-group), allowing independent direction settings

#### 🌿 Improvements

\- Added around to Matrix.[setLayout()](../reference/math/Matrix.md#setlayout-layout-ilayoutdata-origin-ipointdata-around-ipointdata-matrix) / [getLayout()](../reference/math/Matrix.md#setlayout-layout-ilayoutdata-origin-ipointdata-around-ipointdata-matrix)

\- [export()](../reference/UI/export.md) now automatically hides the slice being exported

\- The origin parameter of [rotateOf()](../reference/UI/rotation.md#rotateof-origin-ialign-ipointdata-addrotation-number-transition-itranstion) / [skewOf()](../reference/UI/skew.md#skewof-origin-ialign-ipointdata-addskewx-number-addskewy-0-resize-boolean-transition-itranstion) now uses [box coordinates](../guide/advanced/coordinate.md#box-坐标系) instead of [inner coordinates](../guide/advanced/coordinate.md#inner-内部坐标系)

#### 🪲 Fixes

\- Fixed blurred text after browser page zoom

\- Fixed Leafer layer export cache resolution issues causing blur at higher pixelRatio

<!-- \- Fixed [leafer-editor](../guide/install/editor/start.md) errors in Mini Programs -->

\- Fixed the [flow auto-layout](../plugin/in/flow/index.md) plugin exposing no variable with global imports

#### 🪴 Project Showcase

[Leafer Mini Game Tutorial: Puzzle](https://juejin.cn/post/7388338139633516595) @子洋

[Leafer Mini Game Center](https://github.com/Alessandro-Pang/leafer-games) @子洋

[Super Mario Game Development Tutorial](https://juejin.cn/post/7392116075674828827) @hhzzcc

[Super Mario Game](https://github.com/hhzzcc/super-mario) @hhzzcc

[leafer-x-tooltip-canvas plugin](https://www.npmjs.com/package/leafer-x-tooltip-canvas) @糖颂缘冥倾

[element-plus-leafer Documentation](https://kooriookami.github.io/element-plus-leafer-docs/zh-CN/) @kooriookami

#### 🌷 Thanks for the Feedback

[@kooriookami](https://github.com/kooriookami) [@rojer95](https://github.com/rojer95) [@3400442579](https://github.com/3400442579) [@826327700](https://github.com/826327700) [@zzzz-bang](https://github.com/zzzz-bang) @xiaou @BO @风之影 @黄某人 @陈随易 @毛豆花生 @Max @L @糕噗

## 2024 / 06 / 30

> v1.0.0 stable

#### 🌱 New Features 🎉🎉🎉

\- 🌸 [Flow auto-layout plugin](../plugin/in/flow/index.md) released 🎉🎉🎉

\- 🌸 The [official documentation](https://github.com/leaferjs/docs), [example code](https://github.com/leaferjs/code), and [automated tests](https://github.com/leaferjs/test) are organized and available on GitHub

\- 🌸 An initial [contribution guide](../contribute/guide.md) is ready; detailed pull request and automated testing guides will follow next week

\- Element properties are now optional and accept undefined under TypeScript `strictNullChecks`

\- Added [app.config.wheel.disabled](../reference/config/app/wheel.md#wheeldisabled-boolean) to disable wheel events

\- [export()](../reference/UI/export.md#关键方法), [toJSON()](../reference/UI/json.md#tojson-iuiinputdata), and [toString()](../reference/UI/json.md#tostring-options-ijsonoptions-string) now support JSON export options, including element local matrices

\- Added the graphics editor's [editor.config.mask](../plugin/in/editor/config/style.md#mask-string) option for image cropping and similar scenarios.

#### 🪲 Fixes

\- Fixed interaction events failing to propagate upward when an element is destroyed

\- Fixed left-clicks triggering pointer.menu_tap after its first invocation

\- Fixed editor selection errors after App destruction

\- Fixed textOverflow `...` occasionally extending beyond the edit box

#### 🌿 Improvements

\- Improved Group.[resizeWidth()](../reference/UI/resize.md) / [resizeHeight()](../reference/UI/resize.md) positioning accuracy

\- Added console warnings when the final canvas has no width or height

#### API Removals (Previously Announced)

\- Removed element getWorld(); use [getLayoutBounds()](../reference/UI/bounds.md#关键方法)

#### 🌷 Thanks for the Feedback

[@canbaoSama](https://github.com/canbaoSama) [@zzzz-bang](https://github.com/zzzz-bang) @Nevermore @南 @黄某人 @周游 @笑 @鸭梨 @do @王进元

## 2024 / 06 / 21

> v1.0.0-rc.28

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Major official documentation redesign for easier onboarding, illustrations, examples, and content discovery 🎉🎉🎉

\- 🌸 Released the [leafer-editor](../guide/install/editor/start.md) graphics editing package with commonly used plugins 🎉🎉🎉

\- 🌸 [Flow auto-layout](../plugin/in/flow/index.md) and [text editing](../plugin/in/text-editor/index.md) plugins enter public beta 🎉🎉🎉

\- App now supports [addAt()](../reference/display/App.md#addat-child-leafer-index-number), [addBefore()](../reference/display/App.md#addat-child-leafer-index-number), and [addAfter()](../reference/display/App.md#addat-child-leafer-index-number) for child Leafer layers

\- App structures now support changing Leafer.[zIndex](../reference/display/Leafer.md#zindex-number) to adjust stacking order [#70](https://github.com/leaferjs/leafer-ui/issues/70)

\- Added editor.[updateEditBox()](../plugin/in/editor/index.md#updateeditbox) to manually update edit box dimensions after aligning multiple elements

\- [export()](../reference/UI/export.md#export) now supports lazy-loaded images and adds smooth and contextSetting canvas options.

#### 🪲 Fixes

\- 🌸 Fixed graphics editor configuration not updating immediately [#150](https://github.com/leaferjs/leafer-ui/issues/150)

\- Fixed an unwanted first-line break when text width is smaller than font size

#### 🌿 Improvements

\- Improved export sharpness by drawing original images directly

#### 🍃 API Changes (Important)

- Renamed app.config.cursor.stop to [app.config.cursor](../reference/config/app/base.md#cursor-boolean)

#### 🌷 Thanks for the Feedback

[@Alfen2309](https://github.com/Alfen2309)、 [@rojer95 ](https://github.com/rojer95) @杨 🐑🐑 @黄某人 @ozar @BO

## 2024 / 06 / 13

> v1.0.0-rc.27

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Added element [setAttr()](../reference/UI/data.md#setattr-name-string-value-any), [getAttr()](../reference/UI/data.md#setattr-name-string-value-any), and [getComputedAttr()](../reference/UI/data.md#setattr-name-string-value-any) for convenient data access

\- 🌸 Added the element [data](../reference/UI/data.md) object for custom user data

\- 🌸 [Canvas](../reference/display/Canvas.md) elements now support hitFill pixel hit testing

#### 🪲 Fixes

\- 🌸 Fixed hitFill pixel hit testing

\- 🌸 Fixed dragging flicker when [dragBounds](../reference/UI/draggable.md#dragbounds-iboundsdata-parent) is parent and the element is larger than its parent

#### 🌷 Thanks for the Feedback

@xiaou @陈随易 @.. @开始学习开始

## 2024 / 06 / 12

> v1.0.0-rc.26

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Added element / group [lockRatio](../reference/UI/editable.md#lockratio-boolean) to independently lock aspect ratios

\- 🌸 Added element / group [resizeWidth()](../reference/UI/resize.md) / [resizeHeight()](../reference/UI/resize.md)

\- Added Box.[resizeChildren](../reference/UI/resize.md#resizechildren-boolean) to control whether children resize with it

\- Added Text.[resizeFontSize](../reference/UI/resize.md#resizefontsize-boolean) to independently control font resizing

\- Added [config.keyEvent](../reference/config/app/base.md#keyevent-boolean) to control keyboard event reception

\- Added DragEvent.[getPageBounds()](../reference/event/ui/Drag.md#getpagebounds-iboundsdata) for drag bounds, useful for quickly [creating shapes](../plugin/in/editor/index.md#创建图形模式)

\- Added Bounds.[setPoint()](../reference/math/Bounds.md#setpoint-point-ipointdata-bounds)

#### 🪴 Graphics Editor Plugin

\- 🌸 Added examples for [creating shapes](../plugin/in/editor/index.md#创建图形模式) and [manually rotating elements](../plugin/in/editor/index.md#手动旋转元素)

\- 🌸 Listen to editor [`drag.start`](../reference/event/ui/Drag.md) and [`drag.end`](../reference/event/ui/Drag.md) to [record history states](../plugin/in/editor/index.md#历史记录)

\- 🌸 Added [InnerEditorEvent](../plugin/in/editor/event/InnerEditorEvent.md) and [EditorGroupEvent](../plugin/in/editor/event/EditorGroupEvent.md)

\- [openInnerEditor()](../plugin/in/editor/index.md#openinnereditor-target-ui) now accepts a target directly

\- Elements inside groups can now be selected and manipulated directly from the sidebar

\- Set [resizeable](../plugin/in/editor/config/enable.md#resizeable-boolean-zoom) to zoom for mobile gesture scaling

\- Set [rotateable](../plugin/in/editor/config/enable.md#rotateable-boolean-rotate) to rotate for mobile gesture rotation

\- Fixed auto-sized text height becoming fixed when its width is adjusted

\- Fixed locking and automatically dismissed the edit box

#### 🪴 Auto-Layout Plugin

\- Added [lockRatio](/plugin/in/flow/#lockratio-boolean) to preserve original aspect ratios during automatic sizing

\- Improved element resize control

#### 🪴 Text Editing Plugin

\- Added open / close events via [InnerEditorEvent](../plugin/in/editor/event/InnerEditorEvent.md)

\- Added [config.selectAll](../plugin/in/text-editor/index.md) to control automatic text selection on double-click

\- Fixed inconsistent editing bounds for text with padding

\- Fixed text appearing black during editing when using gradients or color objects

\- Fixed text wrapping rules

\- Fixed the engine still handling keyboard events during text editing, causing accidental operations

#### 🪲 Fixes

\- 🌸 Fixed content outside masks being draggable

\- Fixed overly fast multitouch rotation and scaling on iPhones

\- Fixed hitFill `pixel` behavior on backgrounds without semi-transparency

\- Fixed multiple straight lines drifting after editing

#### 🌿 Improvements

Box elements with one fixed dimension can now expand automatically like HTML DIVs

Chrome does not destroy instances on page refresh; explicitly destroy them or add [automatic destruction](../reference/display/Leafer.md#监听浏览器-unload-事件自动销毁) code as needed

#### 🌷 Thanks for the Feedback

[@rojer95](https://github.com/rojer95) @xiaou @陈随易 @黄某人 @风之影 @开始学习开始 @if

## 2024 / 06 / 04

> v1.0.0-rc.25

#### 🌱 New Features 🎉🎉🎉

\- 🌸 [Flow auto-layout plugin](../plugin/in/flow/index.md) alpha private beta released 🎉🎉🎉

\- 🌸 [Text editing plugin](../plugin/in/text-editor/index.md) alpha private beta released 🎉🎉🎉

## 2024 / 06 / 03

> v1.0.0-rc.24

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Added Leafer.[clientBounds](../reference/display/Leafer.md#clientbounds-iboundsdata) for the engine's browser window position in client coordinates and its dimensions

\- 🌸 Added Leafer.[getWorldPointByClient()](../reference/display/Leafer.md#getworldpointbyclient-clientpoint-iclientpointdata-update-boolean-ipointdata) to convert native browser event coordinates into engine coordinates

\- 🌸 Element [visible](../reference/UI/visible.md) now supports behavior similar to CSS [`display: none`](../reference/UI/visible.md)

\- Added Image.[load()](../reference/display/Image.md#load) to manually load images and obtain natural dimensions before adding them to a Leafer

\- Images now preserve their original aspect ratio when only width or height is specified

\- Gradient [from](../reference/UI/paint/linear.md#from-ialign-iunitpointdata) / [to](../reference/UI/paint/linear.md#from-ialign-iunitpointdata) now support semantic alignments and precise pixel values

\- Gradient [stops](../reference/UI/paint/linear.md#stops-colorstop-stringcolor) now accepts arrays of color strings with automatic offsets

#### 🪲 Fixes

\- 🌸 Fixed pointer.move listeners not firing after toggling app.tree.hittable from false back to true

\- 🌸 Fixed insufficient outside stroke renderBounds causing clipping, including text shadow issues

\- Fixed Line not allowing editOuter overrides

\- Fixed spaces disappearing after clipping multiline text

\- Fixed rendering artifacts when a rectangle's inside stroke exceeds its dimensions

\- Fixed path string parsing of unseparated values such as 00 and .123.12

#### 🌿 Improvements

\- 🌸 Straight-line paths now use the line edit tool whenever detected

\- 🌸 Text resizing now supports fontSize; set [editSize = 'font-size'](../plugin/in/editor/config/base.md) in [Text.editConfig](../reference/UI/editable.md#editconfig-ieditorconfig)

\- Improved Box layout and rendering performance

\- Made element stroke bounds more precise using strokeWidth-based expansion for easier Flow layout

\- long_press and tap [no longer fire together](../reference/event/ui/Pointer.md#多种点击事件同时只触发一个), allowing mobile long presses to open menus and taps to dismiss them

#### 🍃 API Changes (Important)

\- 🌸 Gradient from / to percentage coordinates now require [type: 'percent'](../reference/UI/paint/linear.md#from-ialign-iunitpointdata)

#### 🪴 Project Showcase

\- 🌸 [Bead Design](https://leaferjs.com/ui/guide/install/ui/miniapp/start.html#%E4%BD%93%E9%AA%8C%E4%BA%A7%E5%93%81%E6%A1%88%E4%BE%8B) <badge>Create Beautiful Bead Designs in a WeChat Mini Program</badge> @&荷@逸…

#### 🌷 Thanks for the Feedback

[@826327700](https://github.com/826327700) @表单开发 @吗喽一号 @xiaou @黄某人 @晓荷 @Lauginwing @Misakey @胜行天下

## 2024 / 05 / 24

> v1.0.0-rc.23

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Added Node.js import support to all official plugins

\- 🌸 Added element [origin](../reference/UI/origin.md), equivalent to CSS transform-origin, for scaling and rotation

\- Added element [offsetX](../reference/UI/offset.md) / [offsetY](../reference/UI/offset.md) for positioning offsets in animations and interaction states

\- Added Box / Frame [scrollX](../reference/display/Box.md#滚动属性) / [scrollY](../reference/display/Box.md#滚动属性) to scroll children and implement scrollbars

\- Added element [findId()](../reference/UI/findOne.md#findid-id-number-string-ui) for numeric IDs

\- Added element [findTag()](../reference/UI/find.md#findtag-tag-number-number-ui) for querying multiple tags

\- Element [eraser](../reference/UI/eraser.md) now supports a higher-performance path mode

\- Element [off()](../reference/UI/off.md) now removes all events when type is omitted, or all listeners of one type when listener is omitted

#### 🪲 Fixes

\- 🌸 Fixed documentation canvases becoming blank after returning to a browser tab after some time (a recent Chrome bug)

\- 🌸 Fixed text clipping when textWrap is none and overflow is hide

\- Fixed incorrect App screenshot exports on high-resolution displays

\- Fixed a one-pixel uncleared strip at the bottom of displays with fractional resolution scaling

\- Fixed display issues after mirroring during aspect-ratio-locked scaling

\- Fixed locked elements being draggable

\- Fixed rendering events not firing after reducing canvas size

#### 🍃 API Changes (Important)

\- 🌸 Percentage coordinate objects for around now require [type: 'percent'](../reference/UI/around.md#around-ialign-iunitpointdata)

\- 🌸 Percentage values for [letterSpacing](../reference/display/Text.md#letterspacing-number-iunitdata), [lineHeight](../reference/display/Text.md#lineheight-number-iunitdata), and related text properties now use 0–1 instead of 0–100

\- Renamed image fill alignment property around to [align](../reference/UI/paint/image.md#align-ialign)

\- Merged maskType into [mask](../reference/UI/mask.md) and removed maskType

\- Removed the ?leaf image suffix; configure [Platform.image.suffix](../reference/display/Image.md#图片缓存) if needed

##### API Removals

\- Removed forceFullRender(); use [forceRender()](../reference/display/Leafer.md#forcerender-bounds-iboundsdata-sync-boolean)

\- Removed element editSize; use [editConfig](../reference/UI/editable.md#editconfig-ieditorconfig)

\- Removed the editor's lockMove; use element [draggable](../reference/UI/draggable.md) to lock the x / y axis

#### 🌷 Thanks for the Feedback

[@wr1688](https://github.com/wr1688) [@aston-fu](https://github.com/aston-fu) [@3400442579](https://github.com/3400442579) [@chenyuyu118](https://github.com/chenyuyu118) [@x-tropy](https://github.com/x-tropy) @表单开发 @吗喽一号 @xiaou @毛豆花生 @晓荷 @天地有雪 @Lauginwing @On the way

## 2024 / 04 / 30

> v1.0.0-rc.22

#### 🌱 New Features 🎉🎉🎉

<!-- \- 🌸 Initial text editing plugin development is complete; private beta begins soon. -->

\- 🌸 Added element [dragBounds](../reference/UI/draggable.md#dragbounds-iboundsdata-parent) to restrict dragging to specified bounds or the parent [#110](https://github.com/leaferjs/leafer-ui/issues/110)

\- 🌸 Added image fill [normal](../reference/UI/paint/image.md#mode-imagepaintmode) mode and [around](../reference/UI/paint/image.md#around-idirection) for automatic positioning by alignment [#131](https://github.com/leaferjs/leafer-ui/issues/131)

\- 🌸 [export()](../reference/UI/export.md) now supports exporting JSON files directly

\- Element [draggable](../reference/UI/draggable.md) now supports locking movement to the x or y axis

\- Element [move()](../reference/UI/transform.md#move-x-number-ipointdata-y-0) / [moveWorld()](../reference/UI/transform.md#moveworld-worldx-number-ipointdata-worldy-0) now accept [coordinate objects](../reference/interface/math/Math.md#ipointdata)

\- Added independent element editor properties [editConfig](../reference/UI/editable.md#editconfig-ieditorconfig) / [editOuter](../reference/UI/editable.md#editouter-string) / [editInner](../reference/UI/editable.md#editinner-string)

#### 🪴 Graphics Editor

\- 🌸 For individual selections, the edit box no longer blocks element events and can receive them simultaneously

\- 🌸 Added custom [edit tools](../plugin/in/editor/editOuter/register.md), [inner editors](../plugin/in/editor/editInner/register.md), and tutorials for extending shape, path, and text editing

\- 🌸 Added double-click to enter groups, with manual [openGroup()](../plugin/in/editor/index.md#opengroup-igroup) / [closeGroup()](../plugin/in/editor/index.md#closegroup-igroup)

\- Added double-click to open inner editors, with manual [openInnerEditor()](../plugin/in/editor/index.md#openinnereditor) / [closeInnerEditor()](../plugin/in/editor/index.md#closeinnereditor)

\- Added states [editing](../plugin/in/editor/index.md#editing-boolean) / [innerEditing](../plugin/in/editor/index.md#innerediting-boolean) / [groupOpening](../plugin/in/editor/index.md#groupopening-boolean)

\- Added documentation for [EditBox](../plugin/in/editor/EditBox.md) / [EditPoint](../plugin/in/editor/EditPoint.md) / [EditTool](../plugin/in/editor/EditTool.md) / [InnerEditor](../plugin/in/editor/InnerEditor.md).

\- Added [select()](../plugin/in/editor/index.md#select-target-ui-ui) and [cancel()](../plugin/in/editor/index.md#cancel) for selection and deselection

\- Added [config.hoverStyle](../plugin/in/editor/config/style.md#hover-boolean) for custom hover effects

\- Changed marquee selection stroke width to 1 px

#### 🪲 Fixes

\- 🌸 Fixed incorrect direction of polyline end arrows

\- 🌸 Fixed rendering in single-canvas Apps

\- Fixed Frame.[hitSelf](../reference/UI/hit.md#hitself-boolean) not taking effect

\- Fixed numeric corner radii not being supported by roundRect in WeChat desktop browsers

#### 🌿 Improvements

\- Editor aspect-ratio-locked scaling now uses the diagonal scale ratio for more natural behavior

\- Editor movement now corrects the remaining distance to the drag position instead of using incremental offsets for better accuracy

\- Bound App.zoomLayer to tree to keep page coordinates consistent with tree

#### 🍃 API Changes

Element editSize will be removed; use [editConfig](../reference/UI/editable.md#editconfig-ieditorconfig)

The editor's config.lockMove will be removed; use [draggable](../reference/UI/draggable.md) to lock the x / y axis

The editor's config.dualEvent will be removed; events now trigger automatically

[Edit tool](../plugin/in/editor/EditTool.md).update() no longer receives editor as an argument; it is now a built-in property

Renamed editor.hasTarget to the [editor.editing](../plugin/in/editor/index.md#editing-boolean) state property

Changed Picker.findList to LeafList

#### 🪴 Project Showcase

\- 🌸 [leafer-x-connector](https://www.npmjs.com/package/leafer-x-connector) <badge>Connector Plugin</badge> @A☀️ 云 ☀️A

\- 🌸 [Freeform Image Splitting Tool](https://github.com/wumingluren/PicFreeCutter) @無名路人

\- 🌸 [image-editor-core](https://www.npmjs.com/package/image-editor-core)<badge>Open-Source Image Design SDK</badge> @馒头

#### 🌷 Thanks for the Feedback

[@a-boom](https://github.com/a-boom) [@3400442579](https://github.com/3400442579) @毛豆花生 @ A☀️ 云 ☀️A @馒头 @刘杨 @即兴 @黄某人 @是鲈鱼不是鱼露 @风之影 @จุ๊บ﹏王`小嘿 @colin @小海

## 2024 / 04 / 15

> v1.0.0-rc.21

#### 🌱 New Features 🎉🎉🎉

\- 🌸 [Website redesign](https://www.leaferjs.com/): added Sponsors, Who's Using LeaferJS, Stable Release, Acceleration Plan, Use Cases, and other sections

\- 🌸 Transparent SVG / PNG images now support pixel hit testing with [hitFill = 'pixel'](../reference/UI/hit.md#hitfill-ihittype)

\- 🌸 Added Leafer's [document](../reference/config/app/type.md#document-类型) viewport type for document and web-page applications; requires the scrollbar plugin

\- Added Leafer.[config.move.scroll](../reference/config/app/move.md#move-scroll-boolean-x-y-limit-x-limit-y-limit) to restrict horizontal / vertical scrolling and limit scrolling to content areas

\- Added [version](../reference/display/Leafer.md#版本号) for the version number

\- Added Leafer.[FPS](../reference/display/Leafer.md#fps-number) for the real-time frame rate

\- Added Leafer.[waitInit()](../reference/display/Leafer.md#waitinit-item-function-bind-object) for execution after initialization

\- Added Leafer / Canvas [config.contextSettings](../reference/config/app/canvas.md#contextsettings-icanvasrenderingcontext2dsettings) for native canvas settings such as willReadFrequently.

\- Added Leafer.[config.pointer.hover](../reference/config/app/pointer.md#pointer-hover-boolean) to disable hover events, typically on mobile

\- Added Leafer.[config.move.disabled](../reference/config/app/move.md#move-disabled-boolean) to disable scrolling

\- Added Leafer.[config.zoom.disabled](../reference/config/app/move.md#zoom-disabled-boolean) to disable zooming

\- 🌸 Added [padding](../reference/UI/paint/image.md#padding-ifournumber) to image fill fit mode for easier icon button creation

\- 🌸 Added clearPath() to [Path](../reference/display/Path.md#pen-pathcreator) / [Pen](../reference/display/Pen.md#clear)

\- 🌸 Added [closed](../reference/display/Line.md#closed-boolean) to Line points mode for automatic path closure

\- Added Bounds.[addPoint()](../reference/math/Bounds.md#addpoint-point-ipointdata-bounds)

\- Added PointerEvent.UP.[isCancel](../reference/event/ui/Pointer.md#iscancel-boolean) to identify canceled events

\- Added scrollbar [config.minSize](/plugin/in/scroll/#config-iscrollbarconfig) to constrain minimum scrollbar size

\- Added Debug.[showWarn](../reference/debug/basic.md#showwarn-boolean) to disable console warnings

#### 🪴 Graphics Editor

\- 🌸 Added [config.lockRatio = 'corner'](../plugin/in/editor/config/control.md) to constrain aspect ratios only at the four corners while allowing free resizing at middle handles

\- 🌸 Added [config.select](../plugin/in/editor/config/select.md#select-press-tap) for tap selection, typically on mobile

\- 🌸 Added [config.continuousSelect](../plugin/in/editor/config/select.md#continuousselect-boolean) for consecutive multiple selection by clicking

\- 🌸 Added [config.lockMove](../plugin/in/editor/config/control.md) for x- or y-axis movement locking [#124](https://github.com/leaferjs/leafer-ui/issues/124)

\- Added [config.hideOnSmall](../plugin/in/editor/config/base.md#hideonmove-boolean) to hide handles on small elements

\- Added EditorEvent.[list](../plugin/in/editor/Event.md#list-ui) / [oldList](../plugin/in/editor/Event.md#oldlist-ui)

\- Fixed editable elements remaining draggable after closing the editor

\- Fixed independent rotation cursors being overridden

\- Fixed resize cursors not updating after mirroring elements

\- Fixed Pen rotation having no effect

#### 🪲 Fixes

\- 🌸 Fixed rendering problems caused by NaN layout data

\- 🌸 Fixed non-interactive elements after Leafer JSON initialization or reset()

\- 🌸 Fixed one extra pixel in Box / Frame renderBounds

\- Fixed rendering artifacts on skewed text

\- Fixed fill not taking effect when separately specified for Leafer screenshot export

\- Fixed missing nowWorld errors when loading JSON with fixed stroke widths

\- Fixed scale issues when exporting Box elements [#105](https://github.com/leaferjs/leafer-ui/issues/#105)

\- Fixed screenshot x and y settings not taking effect during App export [#109](https://github.com/leaferjs/leafer-ui/issues/109)

#### 🌿 Improvements

\- The dragging state now becomes false when drag.end fires

#### 🍃 API Changes

Removed pathClosed; use closed

Renamed HitCanvasManager.getImageType() to getPixelType()

#### 🪴 Project Showcase

\- 🌸 [Boundless Cloud Map](https://image.h5ds.com) @馒头

\- 🌸 [NinjaQR Image QR Code Tool](https://ninja-qr.archergu.me/) @ArcherGu

#### 🌷 Thanks for the Feedback

[@QmagicianEX](https://github.com/QmagicianEX) [@340044257](https://github.com/3400442579) [@wumingluren](https://github.com/wumingluren) @馒头 @南 @即兴 @黄某人 @毛豆花生 @测试用户 @踩在 🐢 上的 🐰 @晓荷 @表单开发 @曹吉美爸爸 @葫芦娃是条狗 @安静 🦅

## 2024 / 03 / 30

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Launched the [Million-Cup Coffee Canvas](https://www.leaferjs.com/coffee/) on the website: experience smooth interaction with a million elements ahead of this year's performance acceleration work

\- 🌸 Launched [Sponsor Us and Create Stories Together](../sponsor/index.md) on the website; sponsorship officially opens April 8

#### 🪴 Project Showcase

\- 🌸 [ikon Icon Generator](https://github.com/ArcherGu/ikon) @ArcherGu

## 2024 / 03 / 05

> v1.0.0-rc.19

#### 🪴 New Graphics Editor Features 🎉🎉🎉

\- 🌸 Added [config.keyEvent](../plugin/in/editor/config/event.md) to control keyboard events such as arrow-key movement

\- 🌸 Added [config.dualEvent](../plugin/in/editor/config/event.md) to control whether elements receive tap and other pointer events on the first click

\- 🌸 Added [config.moveable](../plugin/in/editor/config/enable.md) to control element movement

#### 🪲 Fixes

\- 🌸 In view movement mode, the topmost Leafer and elements with isOutside true now receive pointer events

\- 🌸 Fixed occasional selection errors during quick marquee selection due to unsynchronized interaction regions

\- 🌸 Fixed the scrollbar plugin not synchronizing resize events

#### 🍃 API Changes

Removed simulated down events when dragging external content into the canvas

#### 🌷 Thanks for the Feedback

[@QmagicianEX](https://github.com/QmagicianEX) @南 @黄某人 @子洋

## 2024 / 03 / 02

> v1.0.0-rc.18

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Released the [view plugin](../plugin/in/view/index.md), supporting zoom in / out, fit, fit-width, and focusing on elements or regions

\- 🌸 Released the [scrollbar plugin](../plugin/in/scroll/index.md), with on-demand horizontal / vertical scrollbars, dark theme, and custom styles

\- 🌸 Released the [interaction state plugin](../plugin/in/state/index.md), supporting styles for [hover](../reference/UI/state/hover.md), [press](../reference/UI/state/press.md), [focus](../reference/UI/state/focus.md), [selected](../reference/UI/state/selected.md), and [disabled](../reference/UI/state/disabled.md)

\- 🌸 [Path](../reference/display/Path.md) and element [path mode](../reference/UI/path.md) now support quick drawing with a pen

\- Added this-binding parameters to element [waitParent()](../reference/UI/parent.md) / [waitLeafer()](../reference/UI/leafer.md)

\- Added this-binding parameters to Leafer.[waitReady()](../reference/display/Leafer.md#关键方法), [waitViewReady()](../reference/display/Leafer.md#关键方法), and [waitViewCompleted()](../reference/display/Leafer.md#关键方法)

\- Added the view drag inertia toggle [config.move.dragAnimate](../reference/config/app/move.md#move-draganimate-boolean) for mobile page scrolling

\- Added Bounds.[shrink()](../reference/math/Bounds.md#spread-fournumber-ifournumber-bounds); [spread()](../reference/math/Bounds.md#spread-fournumber-ifournumber-bounds) now supports four directional values

\- Added element [getWorldBounds()](../reference/UI/bounds.md#边界转换) for converting custom bounds

\- Added element [getTransform()](../reference/UI/transform.md#关键方法) to get a matrix relative to any ancestor

\- Added element operations [transformWorld()](../reference/UI/transform.md#相对世界坐标系), [moveWorld()](../reference/UI/position.md#关键方法), [scaleOfWorld()](../reference/UI/scale.md#关键方法), [rotateOfWorld()](../reference/UI/rotation.md#关键方法), and others

\- All methods using [`ILocationType`](../api/modules.md#ilocationtype) now support the [page coordinate system](../guide/advanced/coordinate.md#page-场景坐标系)

\- Added the element's read-only [zoomLayer](../reference/UI/leafer.md) property for direct access to the Leafer zoom layer

\- Group initialization now accepts child instances through [children](../reference/display/Group.md#通过-children-属性添加)

\- 🌸 Image export now supports [options.relative](../reference/UI/export.md#export) for exporting relative to any ancestor's scale.

#### 🪲 Fixes

\- 🌸 Fixed occasional one-pixel gaps around exported images

\- 🌸 Fixed original image sharpness during export

\- Fixed arrow sizes not updating after stroke width changes

\- Fixed fit / cover not working when the background image and path element have identical sizes

\- Fixed occasional automatic dragging when returning to the canvas from outside

\- Fixed rich text sometimes not appearing after being added to a Group until another element triggers a refresh

\- Fixed console errors after view dragging in preview mode

#### 🍃 API Changes

Renamed image export options.location to [options.relative](../reference/UI/export.md#export)

Automatic view panning at the interface boundary during element dragging is now disabled by default; enable it with [config.move.dragOut](../reference/config/app/move.md#move-dragout-boolean-number)

View dragging inertia is now disabled by default; enable it with [config.move.dragAnimate](../reference/config/app/move.md#movedrag-animate-boolean)

Removed leafer.setZoomLayer()

View movement mode, such as holding Space or the middle mouse button, no longer dispatches down / up / tap events

#### 🪴 Third-Party Plugins

🌸 [leafer-x-tooltip](https://www.npmjs.com/package/leafer-x-tooltip?activeTab=readme): new tooltip plugin version @子洋

#### 🌷 Thanks for the Feedback

[@毛豆花生](https://github.com/LvHuaiSheng)、[@xuchenxu](https://github.com/xuchenxu) @214L @普通人 @鸭梨 @槐壹 @Lauginwing @南 @黄某人 @表单开发 @无名之辈 @对生活比个耶 @开始学习开始

## 2024 / 02 / 10

> v1.0.0-rc.17

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Released the [arrow plugin](../plugin/in/arrow/index.md), with 12 common arrow styles and support for custom styles

\- 🌸 Improved the custom element [basic tutorial](../reference/display/custom/base/register.md), including TypeScript / JavaScript examples

\- 🌸 Elements now support path mode, matching the [Path](../reference/display/Path.md) property and taking highest priority

\- Added static registerUI() / registerData() methods for JavaScript [custom elements](../reference/display/custom/base/register.md)

\- Added the element destruction event [ChildEvent.DESTROY](../reference/event/basic/Child.md#childevent-destroy)

\- Elements can now retrieve input property values with [get(name)](../reference/UI/data.md#get-iuiinputdata)

\- 🌸 Images now support [pixelRatio](../reference/display/Image.md#pixelratio-number) for high-resolution displays and [lazy](../reference/display/Image.md#lazy-boolean) loading

\- 🌸 Image export now supports [options.onCanvas()](../reference/UI/export.md#export) for drawing additional custom content.

#### 🪲 Fixes

\- Fixed [forceRender()](../reference/display/Leafer.md#forcerender-bounds-iboundsdata-sync-boolean) not working without bounds

\- Fixed strokeCap affecting other elements

\- Fixed incorrect positioning with scale during image export

\- Fixed Leafer / Frame exports being affected by canvas zoom

\- Fixed partial updates after adding elements to an automatically sized Box with only width specified

#### 🍃 API Changes

Renamed ui.\_\_.\_\_autoBounds to ui.\_\_.\_\_autoSize

#### 🌷 Thanks for the Feedback

[@毛豆花生](https://github.com/LvHuaiSheng)、 @开始学习开始 @普通人 @葫芦娃是条狗 @轩辕二狗

## 2024 / 01 / 31

> v1.0.0-rc.12

#### 🌱 New Features 🎉🎉🎉

\- 🌸 Added the lightweight [leafer-draw](../guide/install/draw/start.md) drawing-only package, reducing code size by one fifth.

\- 🌸 [export()](../reference/UI/export.md) now exports individual elements with extensive options

\- Added group opacity matching HTML, Figma, and Sketch

\- 🌸 Added the [page coordinate system](../guide/advanced/coordinate.md) and conversion methods [getPagePoint()](../reference/UI/point/index.md) / [getPage()](../reference/event/ui/UIEvent.md#getpagepoint-ipointdata) / [getPageMove()](../reference/event/ui/Drag.md#getpagemove-ipointdata)

\- 🌸 Added [maskType](../reference/UI/mask.md#masktype-imasktype) for path masks and Photoshop-style clipping masks

\- 🌸 Added element [strokeWidthFixed](../reference/UI/stroke.md#strokewidth-number) to keep stroke widths constant as elements scale

\- Group now supports [pick()](../reference/UI/pick.md) to select elements by coordinates

\- Leafer now supports [forceRender()](../reference/display/Leafer.md#forcerender-bounds-iboundsdata-sync-boolean) for partial re-rendering within specified bounds

\- Leafer now supports manual cursor updates via [updateCursor()](../reference/display/Leafer.md#updatecursor-cursor-icursortype)

\- 🌸 Leafer, Pen, and Group now support [clear()](../reference/display/Group.md#clear) to remove all children

\- Point now supports [scale()](../reference/math/Point.md#缩放) and [scaleOf()](../reference/math/Point.md#缩放)

\- Added global Image cross-origin configuration [crossOrigin](../reference/display/Image.md#图片跨域)

\- Added [PropertyEvent.LEAFER_CHANGE](../reference/event/basic/Property.md) to listen only to the Leafer instance's own property changes

\- nextRender() listeners can now be removed with [removeNextRender()](../reference/UI/nextRender.md)

\- Added [config.pointer.preventDefaultMenu](../reference/config/app/pointer.md#pointer-preventdefaultmenu-boolean) to prevent the default context menu

\- Added right-button canvas panning via [config.move.holdRightKey](../reference/config/app/move.md#move-holdrightkey-boolean)

\- Added the right-button tap menu event [PointerEvent.MENU_TAP](../reference/event/ui/Pointer.md#pointerevent-menu), needed when right-button canvas panning is enabled

\- Added physics-based easing after mouse-driven view dragging.

\- Added element [renderBounds](../reference/UI/bounds.md#renderbounds-iboundsdata)

\- Added Matrix.[withScale()](../reference/math/Matrix.md#withscale-scalex-number-scaley-scalex-imatrixwithscaledata) to temporarily apply a [matrix option](../api/interfaces/IRenderOptions.md) while rendering elements

#### 🌿 Performance

\- Accelerated rendering of reused images to reduce memory and rendering overhead

\- Improved rendering performance for outside strokes, masks, erasers, inner / outer shadows, and blend modes

#### 🪲 Fixes

\- 🌸 Fixed [wheel speed control](../reference/config/app/wheel.md#wheel-zoomspeed-number) not taking effect

\- Fixed group opacity stacking child opacity when masks or blend modes are present

\- Fixed pointer.up not distinguishing left and right buttons

\- Fixed getPath() returning incorrect data when no path exists

\- Fixed inaccessible blob image URLs

#### 🪴 Graphics Editor

\- [group()](../plugin/in/editor/index.md#编组) now accepts JSON or instances

\- 🌸 Added custom angle-aware resize, rotate, and skew [cursors](../plugin/in/editor/config/cursor.md), with a built-in default set.

\- Fixed rotation misalignment with mirrored parents

\- Fixed rendering at 90- and 270-degree rotations

\- Fixed locked elements remaining movable

\- Control handles now use centered strokes

#### 🍃 API Changes

Renamed element isMask to [mask](../reference/UI/mask.md#mask); the previous quick-mask approach is available as a [custom function](../reference/UI/mask.md#快速设置遮罩)

Renamed element isEraser to [eraser](../reference/UI/eraser.md#eraser)

Leafer screenshot exports now require the [screenshot](../reference/UI/export.md#画面截图) parameter

Renamed ImageManager.isPixel() to hasOpacityPixel()

Renamed AnswerType to Answer (import from leafer-ui)

Removed the old plugin registration mechanism @leafer/plugin

Removed the user viewport type; use draw

Removed LeaferCanvas.setCursor; use [updateCursor()](../reference/display/Leafer.md#updatecursor-cursor-icursortype)

Removed Matrix.multiplyParentLayout()

forceFullRender will be removed; use [forceRender()](../reference/display/Leafer.md#forcerender-bounds-iboundsdata-sync-boolean)

removeAll() will be removed; use clear()

#### 🌷 Thanks for the Feedback

[@毛豆花生](https://github.com/LvHuaiSheng)、[@霜序廿](https://shuangxunian.github.io)、[@mhrmsg](https://github.com/mhrmsg)、[@3400442579](https://github.com/3400442579)、[@ieleg](https://github.com/ieleg)、[@zhixiaotong](https://github.com/zhixiaotong)、[@hmwl](https://github.com/hmwl)、[@HeeChung](https://github.com/HeeChung)、[@rojer95](https://github.com/rojer95)、[@wermdany](https://github.com/wermdany) @黄某人 @do @南 @表单开发 @Moom🎶 @X @Knight @即兴 @普通人 @鲸要我保护海 @&荷@逸… @星星小夜曲 @dust @Lauginwing

## 2023 / 12 / 22

> v1.0.0-rc.9

#### New Features

\- Elements now support [getPath()](../reference/UI/getPath.md) / [getPathString()](../reference/UI/getPathString.md)

\- Image fill [clip](../reference/UI/paint/image.md#clip-裁剪模式属性) / [repeat](../reference/UI/paint/image.md#repeat-平铺模式属性) modes now support stretching image size

\- Removed duplicate fill fields from Image and HTMLText exports

#### Fixes

\- Fixed reactive text changes not taking effect in HTMLText

\- Fixed the graphics editor suddenly disappearing when mouse movement values are integers

\- Fixed aliasing when zooming a Canvas used as an eraser

#### Project Showcase

[Open-Source Poster Designer](https://github.com/LvHuaiSheng/gzm-design) @毛豆花生

[leafer-x-ruler](https://www.npmjs.com/package/leafer-x-ruler) <badge>Ruler Guide Plugin</badge> @毛豆花生

[No Resume](https://github.com/shuangxunian/no-resume) @霜序廿

#### Thanks for the Feedback

[@毛豆花生](https://github.com/LvHuaiSheng)、[@霜序廿](https://shuangxunian.github.io)、[@mhrmsg](https://github.com/mhrmsg)、[@xinglufan](https://github.com/xinglufan) 、@do、@..、@南、@YOLO、@&荷@逸…、@Ein

## 2023 / 12 / 07

> v1.0.0-rc.8

#### New Features

\- GitHub issue contributors now receive personal profile links in the acknowledgments.

\- [around](../reference/UI/around.md) now supports nine semantic alignment positions

\- Image fill [fit](../reference/UI/paint/image.md#fit-适应模式属性) / [repeat](../reference/UI/paint/image.md#repeat-平铺模式属性) modes now support detailed repeat parameters

\- Graphics editor [group()](../plugin/in/editor/index.md#group-custom-igroup-igroup) now accepts custom group elements

\- Graphics editor [selection events](../plugin/in/editor/Event.md) now include previous values for application logic

#### Fixes

\- Fully resolved occasional hangs when exporting multiple images simultaneously

\- Fixed proxyData.width not updating initially for auto-sized images

\- Fixed Group selection being blocked by a large image underneath

\- Fixed padding not changing content position for text without explicit dimensions

\- Fixed dragging elements outside the canvas selecting text outside it

#### Changes

```ts
text.padding // Adding padding to text without explicit dimensions now shifts its content, matching expected behavior
```

#### Project Showcase

[Puzzle Game](http://cqyc.com:8888/files/8puzzle.html) @zhk

#### Thanks for the Feedback

[@xiaou66](https://github.com/xiaou66)、[@毛豆花生](https://github.com/LvHuaiSheng)、[@kooriookami](https://github.com/kooriookami)、@zhk、[@霜序廿](https://shuangxunian.github.io)、@YOLO、@YILS、@do、@..、@刘江、@Jerson Suen、@胡萝北、@南、@葫芦娃是条狗、@白月光

## 2023 / 11 / 30

> v1.0.0-rc.7

#### New Features 🎉🎉🎉

\- Added [HTMLText](../plugin/in/html/index.md) rich text rendering

\- Added math classes [Point](../reference/math/Point.md) / [Bounds](../reference/math/Bounds.md) / [Matrix](../reference/math/Matrix.md)

\- Added the high-performance [LeafList](../reference/list/LeafList.md) element list

\- Box now sizes to content when dimensions are unspecified, such as [text with an adaptive background](../reference/display/Box.md#创建自适应背景的文本)

\- Group and Path now support [around](../reference/UI/around.md)

\- Added element operations [setTransform()](../reference/UI/transform.md#关键方法) / [transform()](../reference/UI/transform.md#关键方法) / [skewOf](../reference/UI/transform.md#skewof-origin-ipointdata-skewx-number-skewy-0-resize-boolean) / [dropTo()](../reference/UI/dropTo.md) / [updateLayout()](../reference/UI/layout.md#updatelayout)

\- Added [getLayoutBounds()](../reference/UI/bounds.md#关键方法) / [getLayoutPoints](../reference/UI/bounds.md#关键方法) for oriented bounding boxes (OBBs)

\- Elements can quickly access the root application through [app](../reference/UI/leafer.md)

\- Added [changeAttr()](../reference/UI/custom/changeAttr.md) / [addAttr()](../reference/UI/custom/addAttr.md) for custom element properties with change tracking and JSON export

\- App and Leafer now support [lockLayout()](../reference/display/Leafer.md#布局方法) / [unlockLayout](../reference/display/Leafer.md#布局方法) for manual layout optimization

\- Added [preview / move mode](../reference/config/app/move.md#拖拽时直接平移视图-预览模式) to pan the view directly while dragging

\- Updated the documentation navigation to three levels

#### New Graphics Editor Features 🎉🎉🎉

\- Added hover / selection outlines

\- Added multiple-selection / marquee-selection [editing](../plugin/in/editor/index.md)

\- Added grouping / ungrouping

\- Added bring-to-front / send-to-back

\- Added skew transformations

\- Added fixed-alignment button groups

\- Added extensive style configuration

#### Fixes

\- Fixed strange shapes or spikes on polygons with large cornerRadius values

\- Removed maximum image size restrictions

\- Improved image export

\- Fixed config.zoom changes not taking effect in App structures

\- Fixed reactive data not synchronizing auto-sized images

\- Fixed canvas masks becoming aliased after canvas zoom

#### Changes

```ts
leaf.find((child) => (child.fill ? 1 : 0)) // The callback now returns a number instead of a boolean.
leaf.__layout.checkUpdate() // Renamed to leaf.__layout.update()

Matrix // Renamed decompose() to getLayout()
Bounds // Renamed setByList() to setList()
Point / Matrix / Bounds // Removed copy(); use set(data) directly
// Removed resizeable; use editSize

proxyData // Significantly simplified; please reread the documentation
```

#### Thanks for the Feedback

@毛豆花生 @表单开发 @kooriookami @南 @ieleg @无我 @！^0^丶 @Moom🎶 @do

## 2023 / 10 / 21

> v1.0.0-rc.6

#### New Features

\- The Node.js version now supports the high-performance [NAPI-RS](../guide/install/ui/node/napi.md#skia-napi) canvas backend

\- Added [find()](../reference/UI/find.md) / [findOne()](../reference/UI/findOne.md) to query by id, innerId, className, tag, or callback

\- Elements now support [reactive data](../reference/UI/proxy.md) for Vue, React, and other frontend frameworks

\- Added [textWrap](../reference/display/Text.md#textwrap-itextwrap) to control wrapping, including break wrapping.

\- Added [hitBox](../reference/UI/hit.md#hitbox-boolean) to enable interaction events throughout an element's boxBounds.

\- [Line](../reference/display/Line.md#圆角属性), [Polygon](../reference/display/Polygon.md#圆角属性), and [Star](../reference/display/Star.md#圆角属性) now support cornerRadius

\- [wheel.zoomMode](../reference/config/app/wheel.md#wheel-zoommode-boolean-mouse) now supports `'mouse'` zooming

\- Added custom line / shape [examples](../reference/display/custom/index.md)

#### Fixes

\- Fixed mask opacity being affected by the topmost child

\- Fixed inaccurate hit testing for stroke-only text

\- Fixed textOverflow errors for text without explicit dimensions

#### Changes

```ts
leafer.selector.find() // Removed; use element find() / findOne()
```

#### Thanks for the Feedback

@表单开发 @ahdg6 @毛豆花生 @南 @kooriookami @晓荷

## 2023 / 10 / 12

> v1.0.0-rc.5

#### New Features

\- Added [context menu](../reference/event/ui/Pointer.md#右键菜单-1) events

\- Added [reset](../guide/basic/style.md#重置样式) to reset element style states

\- Added [cursorPoint](../reference/display/Leafer.md#cursorpoint-ipointdata) for the current cursor position

\- Added [custom font instructions](../guide/install/ui/node/start.md#使用自定义字体) for Node.js

#### Fixes

\- Fixed image shadows

\- Fixed rings / rounded rectangles in Node.js

\- Fixed immediate image export after canvas zoom

\- Fixed around animation positioning not updating

#### Thanks for the Feedback

@南 @毛豆花生 @ieleg @evenle

## 2023 / 09 / 29

> v1.0.0-rc.4

#### New Features

\- Added a [new plugin development approach](../plugin/dev.md)

\- Added a [plugin development template](https://github.com/leaferjs/leafer-x/blob/main/template.md)

\- Added [config.cursor](../reference/config/app/base.md#cursor-boolean) to disable cursor functionality.

#### Fixes

\- Fixed display offsets when combining text strokes and shadows.

#### Thanks for the Feedback

@OldGong @ieleg

## 2023 / 09 / 25

> v1.0.0-rc.3

#### New Features

\- [leaf.emit(`PointEvent.DOWN`)](../reference/UI/emit.md) now automatically creates UI event objects.

#### Fixes

\- Fixed unwanted wrapping after text changes

\- Fixed inaccurate bounds with negative-percentage letterSpacing

\- Fixed inaccurate bounds for [Polygon](../reference/display/Polygon.md) with curve set

#### Other

\- WeChat Mini Program on iOS: drawImage cannot draw offscreen canvases, causing a blank screen; awaiting an official fix

#### Thanks for the Feedback

@kooriookami @毛豆花生 @Puppy @葫芦娃是条狗

## 2023 / 09 / 23

> v1.0.0-rc.2

#### Major New Features

\- Added the [graphics editor plugin](../plugin/in/editor/index.md) 🎉🎉🎉

\- Added [JSON import / export](../reference/UI/json.md)

\- Opened the [LeaferJS runtime, testing, and build environment](https://github.com/leaferjs/LeaferJS)

\- Opened the [official plugin repository](https://github.com/leaferjs/leafer-in)

#### Other New Features

\- Added documentation search

\- Added [clone()](../reference/UI/clone.md) to clone elements

\- Added [keyboard events](../reference/event/ui/Key.md), including key.hold, which fires only once while a key is held

\- Added [addMany()](../reference/display/Group.md#批量操作) for adding multiple elements at once

\- Added points drawing for [Line](../reference/display/Line.md) / [Polygon](../reference/display/Polygon.md), with conversion to smooth curves

\- Added [around](../reference/UI/around.md) for drawing, rotation, and scaling around a center point

\- Added [scale](../reference/UI/layout.md#计算属性) to quickly set scaleX and scaleY

\- Added [cursor](../reference/UI/cursor.md) with support for custom system cursors

\- Added [hitRadius](../reference/UI/hit.md#hitradius-number) to independently set the hit radius between elements and the pointer

\- Added [coordinate conversion](../reference/UI/point/index.md) methods

\- Added DragEvent.[getInnerTotal()](../reference/event/ui/Drag.md#转换坐标方法)

\- Added UI.[nextRender()](../reference/UI/nextRender.md) to run callbacks on the next render

\- [waitReady()](../reference/display/Leafer.md#关键方法) 、[waitViewReady()](../reference/display/Leafer.md#关键方法)、 [waitViewCompleted()](../reference/display/Leafer.md#关键方法) - Leafer

\- The [WeChat Mini Program version](../guide/install/ui/miniapp/start.md) now supports App mode and the graphics editor

\- The [Node.js version](../guide/install/ui/node/start.md) now supports both require and import

\- Separated core packages for cross-platform [plugin development and bundling](../plugin/dev.md)

\- Updated the [simulated interaction](../reference/event/simulation.md) documentation

#### Fixes

\- Fixed poster generation failing after a WeChat Mini Program update

\- Fixed inside stroke drawing errors in WeChat Mini Programs

\- Fixed Images not appearing after repeated page refreshes in Node.js

\- Fixed TypeScript errors causing Vue 3 builds to fail

\- Negative element width / height now use [mirroring](../reference/UI/bounds.md#width-number)

\- Fixed incorrect text rendering with negative letterSpacing

\- Fixed draggable element x / y values lagging behind the pointer in DragEvent

\- Fixed inconsistent default fonts between Firefox offscreen and DOM canvases

If SVG cannot be identified from the URL, set format to svg in the [image fill](../reference/UI/paint/image.md#mode-imagepaintmode).

Fixed forceUpdate() updates

#### Changes

```ts
1. Pen, PathCreator tools

moveToEllipse() renamed to drawEllipse()
moveToArc() renamed to drawArc()
Added drawPoints()

2. Star element

Renamed points to corners

3. Removed layout.decomposeTransform()

4. Plugin

The plugin mechanism has changed to support on-demand imports, with a new approach provided
Previous plugins required assigning the LeaferUI object to PluginManager.pow

```

#### Thanks for the Feedback

@Yohann @毛豆花生 @vikkyjain2013 @Lauginwing @南 @葫芦娃是条狗 @hhzzcc_lm

## 2023 / 08 / 30

> v1.0.0-beta.12

#### New Features

\- [Worker version released](../guide/install/ui/worker/start.md) 🎉🎉🎉

#### Fixes

\- Fixed issues caused by updates while images are loading

#### Thanks for the Feedback

@kooriookami @hhzzcc_lm

## 2023 / 08 / 28

> v1.0.0-beta.11

#### Fixes

\- Fixed rotated images becoming blurred or disappearing

\- Fixed errors during automatic image recycling

#### Thanks for the Feedback

@kooriookami

## 2023 / 08 / 25

> v1.0.0-beta.10

#### New Features

\- [Mini Program version released](../guide/install/ui/miniapp/start.md) 🎉🎉🎉

#### Image Module Refactor

\- Significantly improved image rendering performance

\- [SVG](../reference/display/SVG.md) images now support high-resolution scaling

\- Added [LOAD events](../reference/event/basic/Image.md#事件名称)

\- Optimized display of images larger than 4096 × 4096

\- Automatically recycle unreferenced original images

#### Fixes

\- Fixed DOMMatrix errors in Node.js

\- Fixed hangs when exporting large numbers of images in a loop

\- Fixed zIndex not taking effect

\- Fixed centered text rendering without an explicit width

\- Fixed inaccurate single-axis scaleOf positioning after rotation

\- Fixed inaccurate hit coordinates after the canvas changes position on the page

\- Fixed missing pointer.up when dragging external content into the canvas

\- pointer.leave now fires before pointer.enter

\- Improved engine and element destruction

#### Changes

\- Plugins now support only one usePlugin() call

\- Removed Leafer's ImageManager instance; ImageManager is now a static class sharing image resources globally

#### Thanks for the Feedback

@kooriookami @hhzzcc_lm @Puppy @俊 @penguin0731 @ousiri

## 2023 / 08 / 05

> v1.0.0-beta.8

#### New Features

\- Initial Mini Program implementation completed

\- Added event coordinate conversion methods for [PointerEvent](../reference/event/ui/Pointer.md#转换坐标方法) / [DragEvent](../reference/event/ui/Drag.md#转换坐标方法) / [MoveEvent](../reference/event/ui/Move.md#转换坐标方法)

\- Auto-sized text now supports alignment

\- Added a plugin method for [accessing the Leafer engine](../plugin/dev.md#关键方法)

#### Fixes

\- Fixed Image dimensions not updating automatically after URL changes

\- Fixed spaces having zero width in Text

\- Fixed leafer.export sometimes not running

\- Fixed flickering in multilayer structures on Windows

\- Fixed display offsets when creating elements without coordinates

\- Fixed inaccurate positioning when Canvas.draw() draws Groups with blend modes

\- Fixed strokeWidth 0 not taking effect when stroke is set

#### Event Coordinate Conversion Example

\- Pen tool: press and drag to draw, with canvas zooming and panning

<<< @/code/display/Pen/draw.ts

## 2023 / 07 / 27

> v1.0.0-beta.7

#### Website

\- [Get Involved](../contribute/index.md)

#### New Features

\- Added Group.[removeAll()](../reference/display/Group.md) to remove children

\- Plugins now accept a [configuration object](../plugin/dev.md#关键方法)

#### Fixes

\- Fixed zoomMode not working on Windows

\- Fixed errors when using remove and add together

\- Fixed loading multiple images

\- Fixed Watcher not collecting children when a Group is added

\- Fixed Watcher retaining removed elements in its update list

## 2023 / 07 / 21

> v1.0.0-beta.6

\- [Node.js version released](../guide/install/ui/node/start.md)🎉🎉🎉

\- [Simulate User Interactions](../reference/event/simulation.md)

\- [Scale and Rotate Around a Center Point](../reference/UI/layout.md#关键方法)

\- Added basic animation support

\- [Erasing](../reference/UI/eraser.md)

\- [Image Export](../reference/UI/export.md)

Static Method Renames:

```ts
LeafHelper.moveWorld() // = LeafHelper.move() removed
LeafHelper.zoomOfWorld() // = LeafHelper.zoomOf() removed
LeafHelper.rotateOfWorld() // = LeafHelper.rotateOf() removed
```

## 2023 / 07 / 03

> v1.0.0-beta.2

\- Opened [plugin support](../plugin/dev.md)

\- Created a technical discussion group

#### Website

\- Our Blog

## 2023 / 06 / 26

#### Website

\- Performance test cases

\- Feature examples

\- Acknowledgments for open-source technologies

## 2023 / 06 / 17

> v1.0.0-beta

\- Basic UI components

\- Gradients, image fills, shadows, masks, and clipping

\- Automated tests

\- Developer documentation and API reference
