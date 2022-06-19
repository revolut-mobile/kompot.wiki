## Lifecycle
`onScreenViewAttached(view: View)` is a lifecycle callback telling that the screen view is attached to layout and is ready to appear on the screen. Is is similar to onResume callback of the framework. Make sure that you attach listeners to your view in the lifecycle callback.

`onScreenViewCreated(view: View)` tells that the screen had instantiated your views hierarchy. It is invoked once per screen lifecycle. This is the right place to make initial binding for your views such as text, images etc. Make sure that you don’t assign click listeners in this callback.