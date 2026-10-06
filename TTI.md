# Time to Interactive (TTI)

**Time to interactive ([TTI](Glossary#tti-time-to-interactive))** is a time in milliseconds (ms) spent since the screen's creation starts until the first frame of meaningful content is rendered, ensuring that:

-   All internal setup is ready
-   UI is layout and rendered
-   Most important data has arrived and is shown to user
-   Main thread is ready to process incoming events

TTI always includes native app performance, and also may depend on the network performance. This metrics allow us to monitor how fast user can actually start using the screen in its main purpose. 

See also:

-   [Google's TTI definition for web-development](https://web.dev/interactive/)

## Time To First Render (TTFR)

**Time To First Render (TTFR)** is a time in milliseconds (ms) spent since the screen's creation starts until the screen renders its first frame.

It starts at the same time as general TTI measurement, but may stop earlier. In the most common case screen should be ready to be drawn as soon as possible, but it shouldn't necessarily show meaningful content immediately. Usually screen can show some "pre-loader" and do some heavy initializations in the background. We stop TTFR tracking once the very first frame is drawn so the metric is pretty close to measuring screen's creation time. It allows us to prevent UI thread from freezing on creation which comes with better user experience.

This metric directly impacts TTI and may impact Rendering Performance.

![TTI](https://github.com/bookingcom/perfsuite-ios/assets/983021/f7806e92-7150-45a3-a829-188637c162fd)


# Implementation

Implement `TTIMetricsReceiver` to receive TTI events for your view controllers. 

If you track TTI for your screen: explicitly call `screenIsReady()` in your view controller when it is completely usable (data loaded and displayed). If you do not call this method, screen is considered usable by default after `viewDidAppear` is called. 

The moment of the screen becoming usable should be wisely defined by the developer.

Also, it is always important to carefully maintain the correctness of TTI tracking on the client (e.g. when screen's UI/UX is changed, or refactoring made, or any changes made in screen's initialization process).

#### SwiftUI support

If you screen is purely on SwiftUI you usually still have your own subclass of `UIHostingController`. If you can't call `screenIsReady` method from the view controller, because you don't have the reference to the view controller from your SwiftUI view, you can use `screenIsReadyOnAppear` extension in your SwiftUI view:

```swift
    var body: some View {
      if viewModel.isLoading {
        ProgressView()
      } else {
        Text("Screen is ready").screenIsReadyOnAppear()
      }
    }
```

#### Fragments TTI tracking

All TTI tracking works on the `UIViewController` level. If you want to track TTI for some part of code without corresponding `UIViewController`, for example for a separate banner or a separate row of the screen, you can use fragment TTI tracking. This works manually: you call `PerformanceMonitoring.startFragmentTTI(screen:)`, which returns you an object. And when ready, you call method `fragmentIsRendered` to stop TTFR (not mandatory) and `fragmentIsReady` to stop TTI.

```
self.trackable = try? PerformanceMonitoring.startFragmentTTI(screen: .geniusVipFragmentBookingDetails)
...
if hasDataToShow {
  self.trackable?.fragmentIsReady()
}
```

#### Starting TTI before the screen exists: `screenIsBeingCreated()`

By default a screen's TTI starts when its view controller is created. When the work that leads to a screen starts earlier, for example a tap that first loads data and only then pushes the screen, call `UIViewController.screenIsBeingCreated()` at that moment. The next tracked screen's TTI then starts at the call. If the screen will not open after all (the load failed, the user went back), call `UIViewController.screenCreationCancelled()`.

Since 1.11.5, with a live receiver (see [OpenTelemetry Integration](OpenTelemetry-Integration)) and `Experiments.pendingScreenTTIMeasurements` enabled (the default), the call also opens a pending measurement, so the work between the call and the screen's `viewDidLoad` gets a span:

- **The decision is made at the call.** If a pending measurement is already waiting, it ends as superseded and a new one starts at this call (the last call wins, as for the TTI start). If a tracked screen has already started measuring but has not appeared yet, for example a cached controller, nothing new is opened and only the TTI start moves. Otherwise a pending measurement starts at the call's instant, before the call returns.
- **The next screen adopts it.** The first tracked screen created after the call adopts the pending measurement at its `viewDidLoad`, instead of starting its own. A controller created before the call cannot adopt it.
- **Otherwise it ends with a reason:** `screenCreationCancelled()` was called; a later `screenIsBeingCreated()` superseded it; a screen took the TTI start without adopting it; no screen adopted it within 60 s; or monitoring was disabled.

The TTI value itself is unchanged by this: the anchor works exactly as before 1.11.5. Pass `Experiments(pendingScreenTTIMeasurements: false)` to `PerformanceMonitoring.enable` to keep the pre-1.11.5 behaviour, where the call only moves the TTI start.

#### When a screen never calls `screenIsReady()`

TTI ends at `max(screenIsReady, viewDidAppear)`. A screen that never calls `screenIsReady()` (or `.screenIsReadyOnAppear()`) reports from the `viewWillDisappear` fallback, with TTI ending at `viewDidAppear`. Since 1.11.5 `TTIMetrics.readyFallback` is `true` on that path, so receivers can tell a fallback from a real readiness signal.
