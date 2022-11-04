# Components overview
In the previous sections, we've created a simple screen that shows text. But real situations require us to support more complex logic to present a part of UI on the screen.

Let's take a look at how you can create a screen using Kompot framework.

First things first, you need to decouple your logic. Every architecture stands for the idea that business, presentation, and render logic should be decoupled to make our code clean, maintainable and testable.

Kompot framework introduces `ScreenModel`, `StateMapper` and `Screen` components to offer you an easy way to decouple your logic and establish a clean data flow.

[[img/data_flow.png]]

> Screen components build a unidirectional data flow for a clear UI output. We'll explain the purpose of each components below on this page.

## Screen

The screen is like an android fragment. Its goal is to render data or, in other words, show view hierarchy to the end-users. To keep the screen logic as simple as possible, we define data in the format most convenient for the rendering. That's why the screen uses `UIState` - a simple structure that describes how to render UI.

## ScreenModel

`ScreenModel` hosts all your presentation logic. The model can access data, perform calculations and manage business logic. All its calculations produce a `DomainState`. `DomainState` is a structure that describes a state of screen business logic.

## StateMapper

`StateMapper` is responsible for mapping `DomainState` to the `UIState`. `ScreenModel` emits a `DomainState` and then uses `StateMapper` to transform this state to `UIState`. After that, `UIState` can be easily rendered on the screen.

## Input and output

In the Wave architecture, every screen has a clear contract that defines its input and output. This way, our screens are independent of the context of their usage, and we can easily integrate them into any flow.
Therefore every screen has `InputData` and `OutputData` defined in its contract.

# Screen implementation

Let's try all those components in action. We will build a screen that asks users for input. It will be a part of the mocked add contact flow presented below. In the further sections, we will cover how easily you can build the whole flow with the Kompot framework.

[[img/screens/mock_add_contact.gif]]

The complete code of the screen is available [HERE.]

## Input screen contract

We use the contract to describe interfaces and a structure for the screen components:

```kotlin
interface InputScreenContract {

    interface ScreenModelApi : ScreenModel<UIState, OutputData> {
        fun onInputChanged(text: String)
        fun onActionClick()
    }
    
    @Parcelize
    data class InputData(
        val inputType: InputType
    ) : IOData.Input

    enum class InputType { FIRST_NAME, LAST_NAME }
    
    data class OutputData(
        val text: String
    ) : IOData.Output

    data class DomainState(
        val inputType: InputType,
        val inputText: String
    ) : ScreenStates.Domain

    data class UIState(
        val inputHint: String,
        val inputText: String
    ) : ScreenStates.UI
}
```

`ScreenModelApi` is a high-level contract used by the screen to communicate with its model.

Input data (`InputData`) accepts enum with two types: `FIRST_NAME` and `LAST_NAME`. The flow will pass this data to a screen to manage the input type that this screen is responsible for.

The output of this screen (`OutputData`) is what the user typed in the edit field.

## Input screen state mapper

Now we are ready to define our `StateMapper`.

The logic here is very simple. The goal is to transform the screen's InputType to the corresponding hints and set a correct input state:

```kotlin
class InputStateMapper @Inject constructor() : StateMapper<DomainState, UIState> {

    override fun mapState(domainState: DomainState): UIState {
        return UIState(
            inputHint = when (domainState.inputType) {
                InputType.FIRST_NAME -> "Input first name"
                InputType.LAST_NAME -> "Input last name"
            },
            inputText = domainState.inputText
        )
    }
}
```

## Input screen model

```kotlin
internal class InputScreenModel @Inject constructor(
    stateMapper: StateMapper<DomainState, UIState>,
    inputData: InputData
) : BaseScreenModel<DomainState, UIState, OutputData>(stateMapper), ScreenModelApi {

    override val initialState = DomainState(
        inputType = inputData.inputType,
        inputText = ""
    )

    override fun onActionClick() {
        postScreenResult(OutputData(state.inputText))
    }

    override fun onInputChanged(text: String) {
        updateState {
            copy(inputText = text)
        }
    }
}
```

`InputScreenModel` responds to the input events and sets a state of the logic using `DomainState` structure.
Every event modifies the logic so there are many emissions of the `DomainState` during the screen model's lifecycle. Therefore we need to provide an initial state and emit a new `DomainState` after every change.

In our case, `onInputChanged(text: String)` method is the main source of changes. To have the DomainState updated, you use the `updateState` method. It receives a lambda that has the current state as a receiver param and creates a new domain state inside.

Each `updateState` invocation will use newly created domain state to render it on the screen. For that purpose, StateMapper will map the domain state to the UI state, and the Screen will do the rendering.

When users click on the “Continue“ button, we call `postScreenResult()` with the screen output. This method will notify a parent flow that this screen completed all the work, so this flow can decide what to do with the output and what is the next navigation target.

## Input screen

```kotlin
class InputScreen(inputData: InputData) : BaseScreen<UIState, InputData, OutputData>(inputData) {

    override val layoutId = R.layout.screen_input
    private val binding by viewBinding(ScreenInputBinding::bind)

    override val screenComponent by lazy(LazyThreadSafetyMode.NONE) {
        (flowComponent as InputScreenInjector)
            .getInputScreenComponentBuilder()
            .screen(this)
            .inputData(inputData)
            .build()
    }

    override val screenModel by lazy(LazyThreadSafetyMode.NONE) { screenComponent.screenModel }

    override fun onScreenViewAttached(view: View) {
        super.onScreenViewAttached(view)

        binding.vInput.textFlow()
            .collectTillDetachView { text ->
                screenModel.onInputChanged(text)
            }

        binding.btnContinue.setOnClickListener {
            screenModel.onActionClick()
        }
    }

    override fun bindScreen(uiState: UIState, payload: ScreenStates.UIPayload?) {
        binding.vInput.setInputHint(uiState.inputHint)
        binding.vInput.setInputText(uiState.inputText)
    }
}
```

InputScreen will render the `UIState` that is produced by a screen model. In the `bindScreen()` method you can specify how to bind your views with the `UIState` data.

The other responsibility of the screen is to listen to the view's events and pass them to the screen model. You can see an example in `onScreenViewAttached()` method.

ScreenModel is provided to a screen with the help of the Dagger dependency injection. You can find an example of how to set up dagger to provide all screen components on our [Build your first screen](https://github.com/revolut-mobile/kompot/wiki/Build-your-first-screen) page.

[HERE.]: https://github.com/revolut-mobile/kompot/tree/main/samples/build_first_flow/app/src/main/java/com/revolut/kompot/build_first_flow/screen/input