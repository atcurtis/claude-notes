# UI tests in a hidden browser pane: CSS transitions can stall

When an agent drives a page in a browser pane that isn't on screen, a working
page can look broken. **Observed** in the Claude desktop app's built-in browser
on Linux, with a Bootstrap modal.

- **Transitions may not finish.** The modal stayed at `showing` for more than
  10 seconds and never reached `show`. `document.visibilityState` still said
  `visible`, so the page can't tell.
- **Clicks during the stalled transition can be lost,** which looks like a dead
  button.
- **Taking a screenshot moves it on.** Probably no frames are drawn while the
  pane is hidden, so `transitionend` never fires (**inferred**).

**So** take a screenshot after each step that starts an animation, or show the
pane. Wait for the state you need, such as the dialog's text, instead of a
transition class. Before reporting a dead button, try again with the pane
visible.
