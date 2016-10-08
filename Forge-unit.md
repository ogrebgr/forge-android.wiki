# Forge unit

The main building block of a regular Android application is the 'Activity'. The main building block of a Forge application is the *Forge unit* or just *unit* for short. You can have plain Activities in your Forge application but in order to use the forge goodies you will have to create an *unit*.

* *Forge unit* provides two main features:
* separation between business logic and presentation
* convenient handling of rotation (and other configuration changes)

To have an *unit* you need to create two things:
* Activity component - that is an Activity that implements 'UnitActivity'. It will be responsible for the presentation
* Resident component - class that implements 'ResidentComponent'. Forge framework ensures that a resident component is created by it's activity, it is **paired to it** and **stays resident** even during configuration changes like rotation and it is **re-paired** to the recreated activity. Resident components contain the business logic. Below we will see more details how exactly that works and how to use it.


To create a Forge-android application you need to create Application class that extends ['UnitApplication'](https://github.com/ogrebgr/forge-android/blob/master/forge-android/src/main/java/com/bolyartech/forge/android/app_unit/UnitApplication.java). Using its ['UnitManager'](https://github.com/ogrebgr/forge-android/blob/master/forge-android/src/main/java/com/bolyartech/forge/android/app_unit/UnitManagerImpl.java) the application takes care to create, keep resident and destroy the resident components as needed. All this is transparent for the developer and he/she does not have to do anything about it, it just works behind the scenes.

For a minimalistic example of how to create a Forge application from scratch please go to [forge-admin-examples-basic](https://github.com/ogrebgr/forge-android-examples-basic)

## Unit components lifecycle

When Android is about to start an Activity it first instantiates Activity's object and then calls its 'onCreate()' method. 'UnitApplication' using an [ActivityLifecycleCallback](https://developer.android.com/reference/android/support/test/runner/lifecycle/ActivityLifecycleCallback.html) intercepts the activity's lifecycle events and feeds them to the 'UnitManager' which takes care to create, manage and destroy the resident components.

Each unit activity have to inherit [UnitActivity](https://github.com/ogrebgr/forge-android/blob/master/forge-android/src/main/java/com/bolyartech/forge/android/app_unit/UnitActivity.java) interface which contains the 'ResidentComponent createResidentComponent()' abstract method. You have to implement it and create and return your resident component.


TODO
link to javadoc UnitActivity, ResidentComponent, UnitApplication

