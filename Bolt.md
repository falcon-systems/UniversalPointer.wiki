- [What is integrated with Bolt?](#what-is-integrated-with-bolt-)
- [How to integrate](#how-to-integrate)
  * [Installation](#installation)
  * [Example - Walkthrough](#example---walkthrough)

## What is integrated with Bolt?
All game logic uses cases supported via code are supported with Bolt. This means sending/receiving input, single/multiple selects/deselects, group selection manipulations.

## How to integrate

### Installation
1. **Backup your project**. I've had situations were bolt fails to deserialize something and my entire graph is lost.
2. Download and install Bolt.
3. Download and install Universal Pointer
4. Go to the folder titled "Integrations" under the "Universal Pointer" folder and unpack the "Bolt integrations package". If things are executed correctly, you should have a folder called "Bolt" under "Integrations" that has a "Scripts", "Scene", and "Macros" folder.

[[/images/bolt-installation-step-unpack-integration.jpg]]

5. Rebuild Bolt units by going to 'Tools->Bolt->Build Unit Options'.

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/bolt-installation-step-build-unit-options.jpg" width="300px" height="250px"/>

### Example - Walkthrough
1. Open the example scene provided under the bolt integrations folder.

[[/images/bolt-example-3D-walkthrough-step-open-scene.jpg]]

2. Open the "Example 1" macro located under the "Macros" folder.

[[/images/bolt-example-3D-walkthrough-step-open-example-macro.jpg]]

3. Note the "On Unity Event With Params" unit. Until Unity provides an event that can forward parameters, the package will be using this one to link events to logic in bolt.

[[/images/bolt-example-3D-walkthrough-unity-event.jpg]]

4. Hit Play and drag to select multiple game objects. After the drag event ends and the objects are selected, you should see a debug message listing the game objects that were selected.

[[/images/bolt-example-3D-walkthrough-step-play.jpg]]

Sample flow graph included in the package
[[/images/bolt-flow-graph-example.jpg]]