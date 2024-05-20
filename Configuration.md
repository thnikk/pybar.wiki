Pybar stores all of it configuration files in `$XDG_CONFIG_HOME/pybar/` unless otherwise specified with the `-C` flag at startup.

## Options

| Option            | Type      | Default   | Description |
| ---------         | --------- | --------- | ----------- |
| `outputs`         | array     |           | Outputs to show bar on. Bars will appear on all monitors if this is unspecified. |
| `spacing`         | int       | 10        | Spacing around bar |
| `position`        | string    | `bottom`  | `top` or `bottom` position of bar |
| `modules-left`    | array     |           | Modules to show in left section |
| `modules-center`  | array     |           | Modules to show in center section |
| `modules-right`   | array     |           | Modules to show in right section |
| `style`           | string    |           | Path to custom css |
| `namespace`       | string    | `pybar`   | Namespace used by swayfx to set layer effects |
| `modules`         | dict      |           | Configuration for modules |
