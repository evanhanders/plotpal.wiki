<a name=".plotpal.slices"></a>
# plotpal.slices

<a name=".plotpal.slices.Colormesh"></a>
## Colormesh

```python
class Colormesh():
 |  Colormesh(field, x_basis='x', y_basis='z', remove_mean=False, remove_x_mean=False, remove_y_mean=False, cmap='RdBu_r', pos_def=False)
```

A struct containing information about a slice colormesh plot

__Attributes__

- `field (str) `:
        The profile task name
- `x_basis, y_basis (strs) `:
        The dedalus basis names that the profile spans in the x- and y- direction of the plot
- `remove_mean (bool) `:
        If True, remove the mean value of the profile at each time
- `remove_x_mean (bool) `:
        If True, remove the mean value over the axis plotted in the x- direction
- `remove_y_mean (bool) `:
        If True, remove the mean value over the axis plotted in the y- direction
- `cmap  (str) `:
        The matplotlib colormap to plot the colormesh with
- `pos_def (bool) `:
        If True, profile is positive definite and colormap should span from max/min to zero.

<a name=".plotpal.slices.SlicePlotter"></a>
## SlicePlotter

```python
class SlicePlotter(SingleFiletypePlotter)
```

A class for plotting colormeshes of 2D slices of dedalus data.

__Public Methods__

- __init__()
- setup_grid()
- add_colormesh()
- plot_colormeshes()

__Attributes__

- `colormeshes (list) `:
        A list of Colormesh objects

<a name=".plotpal.slices.SlicePlotter.__init__"></a>
### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initializes the slice plotter.

__Arguments__

- __*args, **kwargs __: Additional keyword arguments for super().__init__()

<a name=".plotpal.slices.SlicePlotter.setup_grid"></a>
### setup\_grid

```python
 | setup_grid(*args, **kwargs)
```

Initialize the plot grid for the colormeshes

<a name=".plotpal.slices.SlicePlotter.add_colormesh"></a>
### add\_colormesh

```python
 | add_colormesh(*args, **kwargs)
```

Add a colormesh to the list of meshes to plot

<a name=".plotpal.slices.SlicePlotter.plot_colormeshes"></a>
### plot\_colormeshes

```python
 | plot_colormeshes(start_fig=1, dpi=200)
```

Plot figures of the 2D dedalus data slices at each timestep.

__Arguments__

- __start_fig (int) __:
        The number in the filename for the first write.
- __dpi (int) __:
        The pixel density of the output image

<a name=".plotpal.slices.MultiRunSlicePlotter"></a>
## MultiRunSlicePlotter

```python
class MultiRunSlicePlotter():
 |  MultiRunSlicePlotter(root_dirs, *args, **kwargs)
```

Like the SlicePlotter class, but for comparing multiple runs simultaneously in
a given colormap.

__Public Methods__

- __init__()
- setup_grid()
- add_colormesh()
- plot_colormeshes()

__Attributes__

- `plotters (list) `:
        A list of SlicePlotter objects
- `grid (ColorbarPlotGrid) `:
        A grid for plotting on

<a name=".plotpal.slices.MultiRunSlicePlotter.setup_grid"></a>
### setup\_grid

```python
 | setup_grid(*args, **kwargs)
```

Initialize the plot grid for the colormeshes

<a name=".plotpal.slices.MultiRunSlicePlotter.add_colormesh"></a>
### add\_colormesh

```python
 | add_colormesh(*args, **kwargs)
```

Add a colormesh to the list of meshes to plot

<a name=".plotpal.slices.MultiRunSlicePlotter.plot_colormeshes"></a>
### plot\_colormeshes

```python
 | plot_colormeshes(start_fig=1, dpi=200)
```

Plot figures of the 2D dedalus data slices at each timestep.
For each field being plotted, plot its data for each simulation run

__Arguments__

- __start_fig (int) __:
        The number in the filename for the first write.
- __dpi (int) __:
        The pixel density of the output image

