# Forge unit

The main building block of a regular Android application is the 'Activity'. The main building block of a Forge application is the *Forge unit* or just *unit* for short. You can have plain Activities in your Forge application but in order to use the forge goodies you will have to create an *unit*.

* *Forge unit* provides two main features:
* separation between business logic and presentation
* convenient handling of rotation (and other configuration changes)

A unit is consited of two components:
* Activity component - that is an Activity that implements 'UnitActivity'. It will be responsible for the presentation
* Resident component - class that implements 'ResidentComponent'. Forge framework ensures that a resident component is created by it's activity, it is **paired to it** and **stays resident** even during configuration changes like rotation and it is **re-paired** to the recreated activity. Resident components contain the business logic. 

For a tutorial about how to create a unit please visit [Creating your first unit](Creating-your-first-unit).