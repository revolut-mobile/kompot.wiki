In this section, you'll learn how to set up a framework to write your first (guess what) `HelloWorld!` Screen. The proceeding paragraphs present step by step instructions on how to do all the setup.

You can find the complete project's code described in this section [here.]

[[img/screens/scr_hello_world.png]]

# Setup a framework delegate
The framework setup begins with declaring a fragment that will host the framework:

```kotlin
class AppKompotFragment : KompotFragment() {

    override fun config(): KompotConfig = KompotConfig(
        rootFlow = RootFlowImpl(),
    )
}
```

Then you add a fragment to your main activity:

```xml
<?xml version="1.0" encoding="utf-8"?>
<fragment xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/kompotContainer"
    android:name="com.revolut.kompot.sample.AppKompotFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

(`RootFlowImpl()` described in the next section)


The lifecycle of your screens and flows will be tied to the fragment's lifecycle. Same fragment will also be responsible for hosting the views hierarchy. 

> You can find more info about a KompotConfig and its params in the api reference: [KompotConfig](https://github.com/funriser/Wave/wiki/KompotConfig)

> The best practice would be to use the Kompot framework with a single activity approach in mind, but it will also be fine to use it in the multi-activity application. In this case, you'll need to add a kompot fragment to each of your activities.

# Create your root components

The process of building UI starts with the root flow. As was mentioned in the previous sections, the idea of the framework is reusable flows and screens.
Flow manages screens and the sequence of their appearing to the user. A Screen shows a portion of the UI and lets a user interact with the views.
In the jetpack world, the analogy of root flow would be the `NavHostFragment` which controls child fragments navigation.

[[img/flow_host.png]]

> Flow can be a host for the other flows as well

## Start with describing a contract

A level of abstraction will help your components to know less about each other:

```kotlin
interface RootFlowContract {
    interface FlowModelApi : FlowModel<Step, IOData.EmptyOutput>

    @Parcelize
    class State : FlowState

    sealed class Step : FlowStep {
        @Parcelize
        object DemoScreen : Step()
    }
}
```

Don't worry about details and unknown classes, we'll cover all of them later.

## Write your RootFlow

Flows and Screens have an API structure similar to plain old fragments. You'll be able to define a content view and react to lifecycle events.
A simple `RootFlowImpl` that is sufficient for our HelloWorld app will be like this:

```kotlin
class RootFlowImpl : RootFlow<RootFlowContract.Step, IOData.EmptyInput>(IOData.EmptyInput) {

    override val rootDialogDisplayer by lazy(LazyThreadSafetyMode.NONE) {
        DialogDisplayer(
            loadingDialogDisplayer = DefaultLoadingDialogDisplayer(activity),
            delegates = emptyList()
        )
    }

    override val layoutId = R.layout.flow_root

    override val controllerName = "Root"

    override val component: RootFlowComponent by lazy(LazyThreadSafetyMode.NONE) {
        TODO("Will be covered later on this page")
    }

    override val flowModel by lazy(LazyThreadSafetyMode.NONE) {
        TODO("Will be covered later on this page")
    }

    override val containerForModalNavigation: ControllerContainerFrameLayout
        get() = view.findViewById(R.id.containerModal)
}
```

The corresponding layout (`R.layout.flow_root`):

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.revolut.business.architecture.view.ControllerContainerFrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@android:color/darker_gray">

    <com.revolut.business.architecture.view.ControllerContainerFrameLayout
        android:id="@+id/container"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

    <com.revolut.business.architecture.view.ControllerContainerFrameLayout
        android:id="@+id/containerModal"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:visibility="invisible" />
</com.revolut.business.architecture.view.ControllerContainerFrameLayout>
```

> `@+id/containerModal` will host modal screens and flows. We’ll keep it as a boilerplate for now, but you can its purpose here: [Solve routine problems](https://github.com/funriser/Wave/wiki/Solve-routine-problems)

## Decouple your UI logic

RootFlowModel keeps your flow state and handles navigation logic for the screens it hosts:

```kotlin
class RootFlowModel @Inject constructor() :
    BaseRootFlowModel<RootFlowContract.State, RootFlowContract.Step>(),
    RootFlowContract.FlowModelApi {

    override val initialStep = RootFlowContract.Step.DemoScreen
    override val initialState = RootFlowContract.State()

    override val onExternalActivityOpened: () -> Unit = { }

    override fun getController(step: RootFlowContract.Step): Controller = when (step) {
        is RootFlowContract.Step.DemoScreen -> TODO("Add DemoScreen()")
    }

}
```

Let's take a deeper look at the code above. Flows declare their initial state and step.
We bind `Step` to the screen in the `getController()` method. This way, our root flow becomes aware of which screen should it show for the current step. 

`RootFlowModel` will instantiate demo screen by calling its `getController()` method because we declared `DemoScreen` as the initial step.

[What is Controller?](https://github.com/funriser/Wave/wiki/Controller)

# Instantiate your flow components with Dagger

We use Dagger2 to instantiate the components and inject dependencies into them. It offers a performant and compile-time safe solution to deal with dependencies.

> If you are not familiar with Dagger, we suggest you take a look at this series of articles that describes the concepts and teaches the basics: [Dagger 2 article series](https://medium.com/android-news/dagger-2-part-i-basic-principles-graph-dependencies-scopes-3dfd032ccd82)

Dagger module binds our `RootFlowModel` to its interface:

```kotlin
@Module
internal abstract class RootFlowModule : BaseFlowModule {
    @Binds
    @FlowScope
    abstract fun provideFlowModel(flowModel: RootFlowModel): RootFlowContract.FlowModelApi
}
```

The corresponding Dagger component for the flow will look like this:

```kotlin
@FlowScope
@Subcomponent(
    modules = [RootFlowModule::class]
)
interface RootFlowComponent : BaseFlowComponent {
    val flowModel: RootFlowContract.FlowModelApi

    @Subcomponent.Builder
    interface Builder : BaseFlowComponent.Builder<RootFlowComponent, Builder>
}
```

Then we declare our `AppComponent`. It will be a root component in the dagger graph and will provide our `RootFlowComponent`:

```kotlin
@Singleton
@Component
interface AppComponent {

    val rootFlowComponent: RootFlowComponent.Builder

}
```

And our App class will be responsible to instantiate a graph:

```kotlin
class App: Application() {

    lateinit var appComponent: AppComponent

    override fun onCreate() {
        super.onCreate()

        appComponent = DaggerAppComponent.create()
    }

}
```

In the final step, we provide our `RootFlowComponent` and `RootFlowModel` to our `RootFlowImpl`. Here is the class that we get in the result:

```kotlin
class RootFlowImpl : RootFlow<RootFlowContract.Step, IOData.EmptyInput>(IOData.EmptyInput) {

    override val rootDialogDisplayer by lazy(LazyThreadSafetyMode.NONE) {
        DialogDisplayer(
            loadingDialogDisplayer = DefaultLoadingDialogDisplayer(activity),
            delegates = emptyList()
        )
    }

    override val layoutId = R.layout.flow_root

    override val controllerName = "Root"

    override val component: RootFlowComponent by lazy(LazyThreadSafetyMode.NONE) {
        (activity.application as App)
            .appComponent
            .rootFlowComponent
            .flow(this)
            .build()
    }

    override val flowModel by lazy(LazyThreadSafetyMode.NONE) {
        component.flowModel
    }

    override val containerForModalNavigation: ControllerContainerFrameLayout
        get() = view.findViewById(R.id.containerModal)
}
```

# Create your first screen

As was mentioned above, Flow is like NavHostFragment. It hosts other screens and responsible for navigation logic.
To build our first UI, we need to provide a Screen that our root flow will host.

After we provide a screen, our demo app will have the following structure:

[[img/demo_structure.png]]

> At this moment, you could be surprised about the amount of boilerplate you need to write to make your "Hello world" appear on the screen. But don't worry because the true power of architecture comes when you need to manage more than one demo screen. (For Revolut, it runs an app with more than 300 screens)

So let's show our "Hello world"!

Building the screen is very similar to building a flow. That's why we start with a Screen contract:

```kotlin
interface DemoScreenContract {

    interface ScreenModelApi : ScreenModel<UIState, IOData.EmptyOutput>

    @Parcelize
    data class InputData(val title: String) : IOData.Input

    data class DomainState(
        val title: String
    ) : ScreenStates.Domain

    data class UIState(val title: String) : ScreenStates.UI
}
```

Then we write our DemoScreen itself:

```kotlin
class DemoScreen(title: String) :
    BaseScreen<DemoScreenContract.UIState, DemoScreenContract.InputData, IOData.EmptyOutput>(
        DemoScreenContract.InputData(title)
    ) {

    override val layoutId = R.layout.screen_demo

    override val screenComponent by lazy(LazyThreadSafetyMode.NONE) {
        TODO("Will be covered later on this page")
    }

    override val screenModel by lazy(LazyThreadSafetyMode.NONE) {
        TODO("Will be covered later on this page")
    }

    override fun bindScreen(uiState: DemoScreenContract.UIState, payload: ScreenStates.UIPayload?) {
        view.findViewById<TextView>(R.id.textView).text = uiState.title
    }
}
```

The screen concept is very similar to the fragment. It defines a layout and manages view hierarchy. `bindScreen()` method will populate our views with the data.

The corresponding layout (`R.layout.screen_demo`) for that screen will look like that:

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.revolut.business.architecture.view.ControllerContainerFrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/mainLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@android:color/white">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:textAppearance="@style/TextAppearance.MaterialComponents.Headline5" />

</com.revolut.business.architecture.view.ControllerContainerFrameLayout>
```

## Decouple your screen UI logic

### StateMapper

Unlike root flow that consists of the flow itself (`RootFlowImpl`) and its logic (`RootFlowModel`), screen has three components: Screen, StateMapper and ScreenModel.
StateMapper is responsible for mapping the model state to the UI state that is presented on the screen. Don't worry if this concept is unclear to you at the moment. We'll omit the details for our first HelloWorld screen and will have a detailed overview of the screen components in the next part.

We declare our dummy state mapper this way:

```kotlin
class DemoStateMapper @Inject constructor() : StateMapper<DemoScreenContract.DomainState, DemoScreenContract.UIState> {

    override fun mapState(domainState: DemoScreenContract.DomainState) =
        DemoScreenContract.UIState(domainState.title)
}
```

### ScreenModel

`DemoScreenModel` keeps your screen state and encapsulates the logic of the screen. It uses StateMapper to map model state (`DomainState`) to `UIState` and receives screen input in its constructor.

```kotlin
internal class DemoScreenModel @Inject constructor(
    stateMapper: StateMapper<DemoScreenContract.DomainState, DemoScreenContract.UIState>,
    inputData: DemoScreenContract.InputData
) : BaseScreenModel<DemoScreenContract.DomainState, DemoScreenContract.UIState, IOData.EmptyOutput>(stateMapper),
    DemoScreenContract.ScreenModelApi {

    override val initialState = DemoScreenContract.DomainState(inputData.title)

}
```

# Instantiate your screen components with Dagger

We've declared our main components of the screen, and now it's time to manage screen instantiation with Dagger.

Similar to the RootFlow, we'll start with the Dagger module. Here we tell Dagger how to provide our `DemoStateMapper` and `DemoScreenModel`:

```kotlin
@Module
internal abstract class DemoScreenModule : BaseScreenModule {

    @Binds
    @ScreenScope
    abstract fun provideMapper(mapper: DemoStateMapper): StateMapper<DemoScreenContract.DomainState, DemoScreenContract.UIState>

    @Binds
    @ScreenScope
    abstract fun provideScreenModel(model: DemoScreenModel): DemoScreenContract.ScreenModelApi
}
```

After that, we declare a corresponding component for the screen:

```kotlin
@ScreenScope
@Subcomponent(
    modules = [DemoScreenModule::class]
)
interface DemoScreenComponent : BaseScreenComponent {

    val screenModel: DemoScreenContract.ScreenModelApi

    @Subcomponent.Builder
    interface Builder : BaseScreenComponent.Builder<DemoScreenComponent, Builder> {
        @BindsInstance
        fun inputData(inputData: InputData): Builder
    }
}
```

`RootFlowComponent` will be a parent for the `DemoScreenComponent`. This way our demo screen will be able to receive our flow's dependencies.

That's why we add a corresponding provider method to the `RootFlowComponent`:

```kotlin
@FlowScope
@Subcomponent(
    modules = [RootFlowModule::class]
)
interface RootFlowComponent : BaseFlowComponent {
    val flowModel: RootFlowContract.FlowModelApi

    fun getDemoScreenComponentBuilder(): DemoScreenComponent.Builder

    @Subcomponent.Builder
    interface Builder : BaseFlowComponent.Builder<RootFlowComponent, Builder>
}
```

The last step would be to provide all needed dependencies to our `DemoScreen`. Here is how our screen code will look like after we add the necessary code:

```kotlin
class DemoScreen(title: String) :
    BaseScreen<DemoScreenContract.UIState, DemoScreenContract.InputData, IOData.EmptyOutput>(
        DemoScreenContract.InputData(title)
    ) {

    override val layoutId = R.layout.screen_demo

    override val screenComponent by lazy(LazyThreadSafetyMode.NONE) {
        (flowComponent as RootFlowComponent)
            .getDemoScreenComponentBuilder()
            .screen(this)
            .inputData(inputData)
            .build()
    }

    override val screenModel by lazy(LazyThreadSafetyMode.NONE) {
        screenComponent.screenModel
    }

    override fun bindScreen(uiState: DemoScreenContract.UIState, payload: ScreenStates.UIPayload?) {
        view.findViewById<TextView>(R.id.textView).text = uiState.title
    }
}
```

# Hello world!

Now we are ready to show our "Hello world".

All we need to do is to call `DemoScreen` from our `RootFlowModel` with the corresponding input:

```kotlin
class RootFlowModel @Inject constructor() :
    BaseRootFlowModel<RootFlowContract.State, RootFlowContract.Step>(),
    RootFlowContract.FlowModelApi {

    override val initialStep = RootFlowContract.Step.DemoScreen
    override val initialState = RootFlowContract.State()

    override val onExternalActivityOpened: () -> Unit = { }

    override fun getController(step: RootFlowContract.Step): Controller = when (step) {
        is RootFlowContract.Step.DemoScreen -> DemoScreen("Hello world!")
    }

}
```

[here.]: https://github.com/funriser/Wave/tree/main/samples/build_first_screen

After launching the app, you will see your “Hello World“ on the screen.