# ui_glfw

[ferrebar/ui-glfw](https://pkg.ferron-lang.dev/@ferrebar/ui-glfw) · `anvil add ferrebar/ui-glfw`

Translate a GLFW event stream into events for a Ferrebar `ui.view.Surface`.
This adapter depends on `glfw`, `ui` and `draw`. Games can use the Vulkan
painter independently and can replace this adapter for other window systems.

Keep one `Input.window(window)` per window. Feed it *all* events in order,
including motion while a menu is closed. At dispatch time compute
`Metrics.window(window, scale)`. A positive scale is framebuffer pixels
per logical unit. Pass zero to infer the horizontal pixel ratio. Apply
`m.viewport` and `m.scale` to layout before routing. The two pixel ratios
convert the pointer independently on each axis. Wheel deltas stay logical.
Use `m.screen(rect)` for the inverse conversion to window coordinates.

`input.translate(event, m)` returns an optional UI event. Apply messages
after dispatch, rebuild and lay out again before the next hit test. Deliver
unconsumed input to the game unless a modal owns the viewport. Query
`focused(window)` between batches and send `view.Event.Blur` on loss to
release capture. The desktop package adds IME and clipboard integration.

With Ferron 0.11.0-alpha.5 and GLFW 3.4, run `anvil test --locked pkg`.
The coordinate, wheel and keyboard tests work without opening a window.
