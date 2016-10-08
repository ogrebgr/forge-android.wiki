# Forge unit

*Forge unit* provides two main features:
* separation between business logic and presentation
* convenient handling of rotation (and other configuration changes)

The main building block of a regular Android application is the 'Activity'. The main building block of a Forge application is the *Forge unit* or just *unit* for short. You can have plain Activities in your Forge application but in order to use the forge goodies you will have to create an *unit*.

To create an *unit* you need to create 3 things:
* Activity component - that is an Activity that implements 'UnitActivity'. It will be responsible for the presentation
* Resident component - class that implements 'ResidentComponent'. Forge framework ensures that a resident component is created by it's activity, it is **paired to it** and **stays resident** even during configuration changes like rotation and it is **re-paired** to the recreated activity. Resident components contain the business logic. Below we will see more details how exactly that works and how to use it.
* Resident-to-Activity interface that defines the methods which activity uses to communicate with the 'Resident component'

To create a Forge-android application you need to create Application class that extends ['UnitApplication'](https://github.com/ogrebgr/forge-android/blob/master/forge-android/src/main/java/com/bolyartech/forge/android/app_unit/UnitApplication.java). Using its ['UnitManager'](https://github.com/ogrebgr/forge-android/blob/master/forge-android/src/main/java/com/bolyartech/forge/android/app_unit/UnitManagerImpl.java) the application takes care to create, keep resident and destroy the resident components as needed. 

For a minimalistic example of how to create a Forge application from scratch please go to [forge-admin-examples-basic](https://github.com/ogrebgr/forge-android-examples-basic)


TODO
link to javadoc UnitActivity, ResidentComponent, UnitApplication

