Responsive UI Guidelines — Power Apps Canvas

Layout
- Use `Flexible height` and responsive containers
- Use `ScreenSize.Width` & `Parent.TemplateWidth` to set component sizes dynamically

Examples
- Header height: `If(App.Width < 600, 56, 72)`
- Main container width: `Min(1200, App.Width - 48)`

Containers
- Use `Horizontal` and `Vertical` containers with `Wrap` enabled for mobile
- Use `Width` property formulas: `Max(300, Parent.Width * 0.28)` for side panels

Form controls
- Use `DataCardValue` widths: `Parent.Width` percentage-based
- For galleries, set `TemplateSize` based on App.Width

Testing
- Test at 320px, 768px, 1366px widths in Power Apps preview and in real devices.

