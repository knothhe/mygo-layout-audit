# mygo-layout-audit

Layout guides and a two-point ruler for [MyGo](https://github.com/egoist/mygo) views.

`layoutaudit` wraps any `func(*ui.Context)` view. It draws subtree bounds through
MyGo's public `Root().Debug()`, an optional logical grid, and a manual
horizontal/vertical ruler. Its only non-standard-library import is
`github.com/egoist/mygo/ui`. It does not read widget text or input values.

```sh
go get github.com/knothhe/mygo-layout-audit
```

## Usage

Keep one `State` per native window and mutate it on the UI thread.

```go
import (
    "github.com/egoist/mygo"
    "github.com/egoist/mygo/ui"
    layoutaudit "github.com/knothhe/mygo-layout-audit"
)

var audit = layoutaudit.State{Enabled: true, Outlines: true}

func windowOptions(view func(*ui.Context)) mygo.WindowOptions {
    return mygo.WindowOptions{
        Width: 1120, Height: 760,
        Page: mygo.PageOptions{DevTools: mygo.DevToolsEnabled},
        Content: ui.View(audit.Wrap(view, layoutaudit.Options{
            Labels:   myLocalizedLabels, // optional; nil uses DefaultLabels()
            GridStep: 8,
            TopInset: 56,
        })),
    }
}
```

`Options.Labels` is called on every frame, so a language change updates the
toolbar without recreating the view or discarding draft input. Supply the
`Viewport` and `Distance` formatters from your own catalog, or start from
`DefaultLabels()` and override fields.

## Behavior

- The zero `State` is disabled and adds no elements.
- The wrapper calls the original view with its original context and adds no
  layout parent, so element identities, available size and focus are unchanged.
- Bounds and grid pass pointer events through. Enabling the ruler captures
  clicks. Escape leaves ruler mode before the application's own Escape handler.
- The ruler measures window logical units (DIPs). Resizing the window clears
  points. `Measurement()` exposes a completed measurement for host tooling.
- Ruler points are manual positions. They do not snap to elements and are not an
  automatic spacing or typography score.

## Native inspector

Element tree, picking, box model and computed typography belong to MyGo's own
inspector. Set `Page.DevTools` to `mygo.DevToolsEnabled`; F12 toggles it, and a
host menu can use `mygo.RoleToggleDevTools`. MyGo 0.5.5 does not expose its
layout tree as a public API, so this package does not traverse it.

Builds with the `mygo_noinspector` tag exclude MyGo's inspector.
`InspectorAvailable()` reports this; bounds, grid and ruler keep working.

## Development-only use

The package is meant for development tooling. To keep it out of a production
binary, reference it only from files guarded by a build tag, and provide a
no-op stub for production builds:

```go
//go:build !mygo_noinspector

package app

import layoutaudit "github.com/knothhe/mygo-layout-audit"
```

Check with `go list -deps -tags <production tags> ./cmd/app`.

## Test

```sh
go test ./...
go test -tags mygo_noinspector ./...
```

## License

MIT
