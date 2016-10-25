# Creating side effect operation resident component

In this tutorial we will create a unit with side effect operation resident component. It will have the same functionality as ['More realistic example'](More-realistic-example) but will use `AbstractSideEffectOperationResidentComponent` as a base in order to illustrate its benefits.

'Side effect operation resident component' sounds heavy but in reality is just a resident component that executes an operation and produces some result (or error) in the form of Java object. Whenever you have HTTP request that returns a JSON object and you want that object passed to the activity - Side effect resident component will fit nicely and do the job.

`AbstractSideEffectOperationResidentComponent` builds upon [`OperationResidentComponentImpl`](https://github.com/ogrebgr/forge-android/blob/master/forge-android/src/main/java/com/bolyartech/forge/android/app_unit/OperationResidentComponentImpl.java) which implements [`OperationResidentComponent`](https://github.com/ogrebgr/forge-android/blob/master/forge-android/src/main/java/com/bolyartech/forge/android/app_unit/OperationResidentComponent.java).

The purpose of `OperationResidentComponent` is to define common structure, state and behaviuor (via its implementation) for resident components that execute one or many operations. It defines 3 states that an operation resident component can be in:

* IDLE - resident component is not executing any operation and it is sitting idle, i.e. ready to execute an operation
* BUSY - resident component is currently executing some operation
* ENDED - operation execution has ended, either successfully or in error and the resident component is waiting for the activity to acknowledge this state. When the state is acknowledged - it is switched to IDLE

The operation resident components accept executing new operations **only** when in IDLE state, which effectively means that you can have only one operation executing at a time.

The normal transition between the states is IDLE -> BUSY -> ENDED -> IDLE, i.e. you cannot switch directly from IDLE to ENDED.

When using the `abort()` method we may have IDLE -> BUSY -> IDLE because when called in BUSY state `abort()` switches directly to IDLE. This method is used when we want to abort the current operation while it is running.

You can use directly [`OperationResidentComponentImpl`] but it is not meant for that but just to serve as a building block for more sophisticated and convenient `AbstractSideEffectOperationResidentComponent` and `AbstractMultiOperationResidentComponent`. There is separate [tutorial about `AbstractMultiOperationResidentComponent`](Creating-multi-operation-resident-component).



## Prerequisites

For base project we will use Simplest forge app branch `more_realistic` and we will build upon it.

Clone it with:

`git clone git@github.com:ogrebgr/forge-android-examples-basic.git`

Then switch to `more_realistic` branch:

`git checkout more_realistic`

and import it in Android Studio.


If you don't want to type the code go to the project dir and you can obtain the end result with:

```
git checkout side_effect
```



## Preparations

Let's first start with some tidying up that will make our app look more professional.

### Move dialogs in separate dir

According to [Forge code conventions](Code-conventions) all global dialogs (i.e. used in more than one unit) must be placed in the directory `dialogs/`. Create the directory and move the `DfCommProblem` and `DfCommWait` from `units/realistic` to `dialogs`.

It is redundant to have methods show/hide dialog in each activity so we will use utility class to group all show/hide methods. The name of the class is [`MyDialogs`](https://github.com/ogrebgr/forge-android-examples-basic/blob/side_effect/app/src/main/java/com/bolyartech/forgeexamples/basic/dialogs/MyDialogs.java). It looks like:

```Java
public final class MyDialogs { // (1)
    // Non-instantiable utility class
    private MyDialogs() { // (2)
        throw new AssertionError("No instances allowed"); // (3)
    }


    public static void showCommProblemDialog(FragmentManager fm) {
        if (fm.findFragmentByTag(DfCommProblem.DIALOG_TAG) == null) {
            DfCommProblem fra = new DfCommProblem();
            fra.show(fm, DfCommProblem.DIALOG_TAG);
            fm.executePendingTransactions(); // (4)
        }
    }

    // rest of the file is ommited
```

* (1), (2) and (3) ensure that the class cannot be instantiated even in its methods
* (4) ensure that fragment transaction is executed immediately (this is important in order to prevent situations when dialogs are not hidden because the 'show' transaction is pending execution)

For simple app like ours we will have just 3 methods in it but in real applications it may grow easily to 30-40 methods.


### Move `ExampleData` in separate directory

According to [Forge code conventions](Code-conventions) all global data classes should be located in the directory `data/`. Create the directory and move [`ExampleData`](https://github.com/ogrebgr/forge-android-examples-basic/blob/side_effect/app/src/main/java/com/bolyartech/forgeexamples/basic/data/ExampleData.java) to it. Change the access levels to be `public` because otherwise we will not be able to use it.


### Create base activity

Activities that use operation residents are called Operation activities. In order to avoid code repeating in each such activity we will use a base class [`OpActivity`](https://github.com/ogrebgr/forge-android-examples-basic/blob/side_effect/app/src/main/java/com/bolyartech/forgeexamples/basic/OpActivity.java):


```Java
abstract public class OpActivity<T extends ResidentComponent> extends UnitBaseActivity<T>
        implements OperationResidentComponent.Listener { // (1)


    abstract protected void handleState(); // (2)


    @Override
    public void onResidentOperationStateChanged() { // (3)
        runOnUiThread(new Runnable() { // (4)
            @Override
            public void run() {
                handleState(); // (5)
            }
        });
    }
}
```

* (1) We need to implement `OperationResidentComponent.Listener` in order to be notified about operation resident component's state changes via `onResidentOperationStateChanged()`.
* (2) our activities will have to implement this method in order to handle the state changes
* (3) this method will be called by the resident component when the state changes
* (4) & (5) handleState() will be called on the UI thread because it will have to deal with views which can be touched only on the UI thread.


## Creating the unit

Our unit will reside in `units/side_effect`. Create the directory.


### Creating the resident


#### Creating the resident interface

Interface will be simpler than the one used in 'more_realistic' because `AbstractSideEffectOperationResidentComponent` provides `getLastResult()` method that we will use instead of `ExampleData getExampleData()`;


```Java
public interface ResSideEffect extends SideEffectOperationResidentComponent<ExampleData, Void> {
    void retrieveExampleData();
}

```

`SideEffectOperationResidentComponent` takes two generic type parameters as show in its definition:

```Java
public interface SideEffectOperationResidentComponent<RESULT, ERROR> extends ResidentComponent {
```

In this tutorial we will use just the `RESULT` in the form of `ExampleData`. The `ERROR` will not be used so we pass `Void`.


#### Creating the resident implementation

[ResSideEffectImpl's full source](https://github.com/ogrebgr/forge-android-examples-basic/blob/side_effect/app/src/main/java/com/bolyartech/forgeexamples/basic/units/side_effect/ResSideEffectImpl.java)

We will mostly reuse code from the `more_realistic` tutorial and our resident will look like:

```Java
public class ResSideEffectImpl extends AbstractSideEffectOperationResidentComponent<ExampleData, Void> // (1)
        implements ResSideEffect {
    
    
    private final OkHttpClient mOkHttpClient = new OkHttpClient();

    @Override
    public void retrieveExampleData() {
        if (getOpState() == OperationResidentComponent.OpState.IDLE) { (2)
            switchToBusyState(); // (3)
            Thread t = new Thread(new Runnable() {
                @Override
                public void run() {
                    Request request = new Request.Builder()
                            .url("http://forge-samples.bolyartech.com/realistic.html")
                            .build();


                    try {
                        Response response = mOkHttpClient.newCall(request).execute();
                        JSONObject json = new JSONObject(response.body().string());
                        ExampleData data = ExampleData.fromJson(json);
                        switchToEndedStateSuccess(data); // (4)
                    } catch (JSONException | IOException e) {
                        switchToEndedStateFail(null); // (5)
                    }
                }
            });
            t.start();
        }
    }
}
```

* (1) our resident component extends `AbstractSideEffectOperationResidentComponent` and uses `ExampleData` as `RESULT` type parameter
* (2) we check to insure that the state is IDLE
* (3) first thing we do is to switch the state to BUSY
* (4) when we get the response and transform it successfully to `ExampleData` object we switch to ENDED state with success flag on.
* (5) if there was an error - we switch to ENDED state with success flag off.


Every time the state is switched with some of the methods `switchTo*` our activity is notified via the `onResidentOperationStateChanged()` listener method.


### Creating the activity


Our activity will inherit the prevoiusly created `OpActivity`. 

[ActSideEffect's full source](https://github.com/ogrebgr/forge-android-examples-basic/blob/side_effect/app/src/main/java/com/bolyartech/forgeexamples/basic/units/side_effect/ActSideEffect.java)



```Java
public class ActSideEffect extends OpActivity<ResSideEffect> {
```

First we will have to override `createResidentComponent()`:

```Java
    @NonNull
    @Override
    public ResSideEffect createResidentComponent() {
        return new ResSideEffectImpl();
    }
```

Then we need to override the `onResume()`

```Java
    @Override
    protected void onResume() {
        super.onResume();
        handleState(); // (1)
    }
```

(1) on each `onResume()` we call the `handleState()` in order to update the view depending on the resident's state. `onResume()` might be called after `onCreate()` when activity is (re)created or after `onPause()`. In both cases we need to update the interface to correnspond to the resident's state.



Then we need to override `handleState()`:

```Java
    @Override
    protected synchronized void handleState() {
        switch (getRes().getOpState()) { // (1)
            case IDLE:
                MyDialogs.hideCommWaitDialog(getFragmentManager()); // (2)
                showData(); // (3)
                break;
            case BUSY:
                MyDialogs.showCommWaitDialog(getFragmentManager()); // (4)
                break;
            case ENDED:
                MyDialogs.hideCommWaitDialog(getFragmentManager()); // (5)
                if (getRes().isEndedSuccessfully()) { // (6)
                    onExampleData(); // (7) 
                } else {
                    onError(); // (8)
                }
                getRes().endedStateAcknowledged(); // (9)
                break;
        }
    }
```

* (1) we switch on the resident's state
* (2) on IDLE we generally need to put the activity in "neutral" state, usually that means to be like it is just started. Here we just hide the DfCommWait dialog if it is shown 
* (3) show the data if available. This is mostly to update the screen after activity is recreated after rotation
* (4) on BUSY we just show the DfCommWait dialog (showCommWaitDialog() takes care to avoid double showing if already shown)
* (5) on ENDED we hide the DfCommWait
* (6) we check the operation success flag
* (7) if operation is successful we call `showData()` (see bellow)
* (8) if operation is unsuccessful we call `onError()` (see bellow)
* (9) call `getRes().endedStateAcknowledged()` in order to notify the resident that you have observed the ENDED state and switch to IDLE. Btw, there is shorter alias of `endedStateAcknowledged()` - `ack()`

:exclamation: Please note that the method is `synchronized` in order to avoid race condition when both `onResume()` and the `onResidentOperationStateChanged()` call `handleState()` in the same time.

```Java
    private void showData() {
        ExampleData data = getRes().getLastResult();
        if (data != null) { // (1)
            mTvInt.setText(getString(R.string.act__realistic__tv_int, data.getExampleInt()));
            mTvString.setText(getString(R.string.act__realistic__tv_string, data.getExampleString()));
        }
    }
```

(1) Check if data is available.

:exclamation: Remaining methods are almost identical to these in the previous tutorial so they are omitted here.

:exclamation: Don't forget to set `ActSideEfect` in your `AndroidManifest.xml` as launcher activity.

## How does it work

The forge unit in this tutorial supports handling of rotation (and other configurations changes). Also it uses very straightforward approach in dealing with activity's livecycle events.


In pure Android apps (i.e. non-Forge) you have the burden to deal not only with your business logic but also deal with all the livecycle events and in big activities this becomes very hard and error prone.

Forge framework follows few simple rules to make everything more manageable:

* by using [Forge unit](More-realistic-example) developers don't have to care anymore about preserving activity's state with `onSaveInstanceState()` or deal with rotation by themselfs because now we have the resident component which stays 'alive' and holds all the state that we need. Activities now have to take care only for the presentation and the OS events like `onActivityResult()`
* An activity is only active between `onResume()` and `onPause()` calls and that is why we notify it about resident's state changes only then because that is the only period when it should update its presentation. Developers are now relieved from thinking about (almost) all other livecycle events.
* intentionally very simple and generic state notification is used: `onResidentOperationStateChanged()`. That way dealing with simple tasks stays simple and if you have a complicated task - you can always add addtional methods to your resident's interface to deal with it.
* `handleState()` is called just in two cases: first is in `onResume()` and the second is when resident's state is changed. That way activities become more passive and reactive which helps to avoid the usual spaghetti mess.


## Test it

Run the app and test it. Switch the orientation during the request execution and see how the state is preserved.

:exclamation: request may end in very short time so you may not have time to switch the rotation. You can add artificial delay like this:

```Java
    @Override
    public void retrieveExampleData() {
        switchToBusyState();
        Thread t = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    Thread.sleep(2000); // (1)
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }

                Request request = new Request.Builder()
                        .url("http://forge-samples.bolyartech.com/realistic.html")
                        .build();


                try {
                    Response response = mOkHttpClient.newCall(request).execute();
                    JSONObject json = new JSONObject(response.body().string());
                    ExampleData data = ExampleData.fromJson(json);
                    switchToEndedStateSuccess(data);
                } catch (JSONException | IOException e) {
                    switchToEndedStateFail(null);
                }
            }
        });
        t.start();
    }
```

(1) Sleeping for 2 seconds in order to have time for orientation change


## What's next?

Next tutorial is [Creating multi operation resident component](Creating-multi-operation-resident-component)
