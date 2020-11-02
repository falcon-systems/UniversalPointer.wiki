- [Installation](#installation)
- [What use cases are covered by the tests?](#what-use-cases-are-covered-by-the-tests-)
- [Usage](#usage)
- [Using it for your own scenes](#using-it-for-your-own-scenes)
- [Looking ahead](#looking-ahead)

## Installation
The test package uses Unity's Testing Framework. Unity's testing framework requires using assemblies. I have included a default configuration for assemblies inside the Universal Pointer Package.

## What use cases are covered by the tests?
* Input system receive/process events.
* Selection system single, multiple select, deselect, group selection.

1. Download and import [Unity's testing framework](https://docs.unity3d.com/Packages/com.unity.test-framework@1.1/manual/index.html#installing-unity-test-framework).
2. Make sure [Unity's new input system](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/QuickStartGuide.html) is installed in your project.
3. Import the "TestsPackage" unity package included in the Universal Pointer package.

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/integration-tests-import-package.jpg" width="400px" height="450px"/>

4. Add the included scenes to the build settings. This is needed for the tests to be able to load the scenes and run the assertions. You can ignore this step if you are planning to run the tests in your own scenes.

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/integration-tests-build-settings.jpg" width="450px" height="450px"/>

5. Note: the package includes 3 assemblies: one for the scripts, one for the tests and a reference to the scripts.

## Usage
1. Open the test runner.
2. Make sure "Play Mode" is selected.

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/integration-tests-all-tests.jpg" width="500px" height="450px"/>

3. Click "Run All".

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/integration-tests-run-all.jpg" width="500px" height="450px"/>

By default, the tests will try to open the scenes included with the test package. After the scene is loaded, the tests will attempt to run and validate the assertions.

## Using it for your own scenes
Open any test you want to configure and change the variable "sceneName" to make your own scene.

## Looking ahead
Use the tests to get examples on how the code works. For example, by looking at the tests you can get examples on how to simulate input.
