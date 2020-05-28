<a name=".plotpal.plot_grid"></a>
# plotpal.plot\_grid

<a name=".plotpal.plot_grid.PlotGrid"></a>
## PlotGrid

```python
class PlotGrid()
```

A wrapper for a matplotlib figure with a specified number of rows and columns.

Sets up an even plot grid with a given number of rows and columns.
Axes objects are stored in self.axes, with keys like 'ax_0-1', where
the numbers refer to the column, then row of the plot (so they go
left to right, then top to bottom)

__Public Methods__

- __init__()
- full_row_ax()
- full_col_ax()

__Attributes__

- `axes (OrderedDict) `:
        Contains matplotlib axes objects for plotting
- `fig (matplotlib Figure) `:
        The figure object on which the grid is split up
- `gs (matplotlib Gridspec object) `:
        Object used for splitting up the grid
- `col_size, row_size (ints) `:
        The size of columns, and rows, in grid units
- `nrows, ncols (ints) `:
        Number of rows and columns, respectively, in the image
- `padding (int) `:
        spacing to leave between rows and columns 
        (padding = 10 means 1% of the image space horizontally and vertically should be blank between rows/columns)
- `width, height (floats) `:
        The width and height of the figure in inches

<a name=".plotpal.plot_grid.PlotGrid.__init__"></a>
### \_\_init\_\_

```python
 | __init__(nrows, ncols, padding=50, col_in=3, row_in=3, polar=False)
```

Initialize and create the plot grid.

__Arguments__

- __nrows, ncols (ints) __:
        As in class-level docstring
- __padding (int) __:
        As in class-level docstring
- __col_in, row_in (floats) __:
        The number of inches taken up by each column's width or row's height.

<a name=".plotpal.plot_grid.PlotGrid.full_row_ax"></a>
### full\_row\_ax

```python
 | full_row_ax(row_num)
```

Makes a subplot that takes up a full row

<a name=".plotpal.plot_grid.PlotGrid.full_col_ax"></a>
### full\_col\_ax

```python
 | full_col_ax(col_num)
```

Makes a subplot that takes up a full column

<a name=".plotpal.plot_grid.ColorbarPlotGrid"></a>
## ColorbarPlotGrid

```python
class ColorbarPlotGrid(PlotGrid)
```

An extension of PlotGrid where each subplot axis also shares its space with a colorbar.

__Overriden Public Methods__

- full_row_ax
- full_col_ax

__Additional Attributes__

    cbar_axes (OrderedDict) :
        Contains matplotlib axes objects which should be filled with colorbars.

<a name=".plotpal.plot_grid.ColorbarPlotGrid.__init__"></a>
### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initialize the class

<a name=".plotpal.plot_grid.ColorbarPlotGrid.full_row_ax"></a>
### full\_row\_ax

```python
 | full_row_ax(row_num)
```

Creates a subplot and colorbar that fill a full row

<a name=".plotpal.plot_grid.ColorbarPlotGrid.full_col_ax"></a>
### full\_col\_ax

```python
 | full_col_ax(col_num)
```

Creates a subplot and colorbar that fill a full column

