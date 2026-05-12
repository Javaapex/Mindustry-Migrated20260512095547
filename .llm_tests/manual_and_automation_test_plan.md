**Test Plan for Migrated Java Project**
=====================================

### Unit Test Inventory

| Class/Function | Description | Assert |
| --- | --- | --- |
| `AndroidLauncher.onCreate` | Android app creation | `chooser != null`, `permCallback != null` |
| `AndroidRhinoContext.enter` | Rhino context preparation | `cacheDirectory != null`, `factory != null` |
| `Annotations.Replace` | Method override annotation | `@Replace` is correctly applied |
| `Annotations.Final` | Final method annotation | `@Final` is correctly applied |
| `Annotations.SyncField` | Sync field annotation | `value()` and `clamped()` are correctly applied |
| `Annotations.SyncLocal` | Local field annotation | `@SyncLocal` is correctly applied |
| `Annotations.NoSync` | No sync field annotation | `@NoSync` is correctly applied |

### Automated Test Plan

#### Integration/API Checks

* Verify Android app creation and launch
* Verify Rhino context preparation and usage
* Verify annotation processing and application

#### Regression Suite

* Test all unit tests from the inventory
* Test all integration/API checks
* Test all manual test cases (see below)

### Manual Test Cases

| Test Case | Steps | Expected Result |
| --- | --- | --- |
| Launch App | 1. Launch Android app 2. Verify app creation and launch | App is created and launched successfully |
| Choose File | 1. Open file chooser 2. Select a file 3. Verify file selection | File is selected and verified |
| Prepare Rhino Context | 1. Call `AndroidRhinoContext.enter` 2. Verify Rhino context preparation | Rhino context is prepared and verified |
| Apply Annotations | 1. Apply `@Replace`, `@Final`, `@SyncField`, `@SyncLocal`, and `@NoSync` annotations 2. Verify annotation application | Annotations are correctly applied and verified |

### Version-Migration Focus

* Tests likely to break due to dependency/runtime version changes:
	+ `AndroidLauncher.onCreate` (Android API changes)
	+ `AndroidRhinoContext.enter` (Rhino context preparation changes)
	+ `Annotations` (annotation processing changes)
	+ `AndroidLauncher` (Android app creation and launch changes)
	+ `AndroidRhinoContext` (Rhino context usage changes)

Note: This is a concise test plan and may need to be expanded based on the specific requirements of the project.