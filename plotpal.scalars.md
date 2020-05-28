<a name=".plotpal.scalars"></a>
# plotpal.scalars

<a name=".plotpal.scalars.ScalarFigure"></a>
## ScalarFigure

```python
class ScalarFigure(PlotGrid)
```

A simple extension of the PlotGrid class tailored specifically for scalar line traces.

Scalar traces are put on panels, which are given integer indices.
Panel 0 is the axis subplot to the upper left, and panel indices increase to the
right, and downwards, like reading a book.

__Public Methods__

- __init__()
- add_field()

__Attributes__

- `panels (list) `:
        a list of ordered keys to the plot grid's axes dictionary
- `panel_fields (list) `:
        a list of lists. Each panel has a list of strings that are displayed on that panel.
- `fig_name (string) `:
        an informative string that says what this figure shows

<a name=".plotpal.scalars.ScalarFigure.__init__"></a>
### \_\_init\_\_

```python
 | __init__(*args, fig_name=None, **kwargs)
```

Initialize the object

__Arguments__

- __fig_name (string) __:
        As described in the class docstring
- __*args, **kwargs __: additional args and keyword arguments for the parent class

<a name=".plotpal.scalars.ScalarFigure.add_field"></a>
### add\_field

```python
 | add_field(panel, field, log=False)
```

Add a field to a specified panel

__Arguments__

- __panel (int) __:
        The panel index to add this field to
- __field (str) __:
        Name of dedalus task to plot on this panel
- __log (bool, optional) __:
        If True, log-scale the y-axis of the plot

<a name=".plotpal.scalars.ScalarPlotter"></a>
## ScalarPlotter

```python
class ScalarPlotter(SingleFiletypePlotter)
```

A class for plotting traces of scalar values from dedalus output.

__Methods__

- __init__()
- load_figures()
- plot_figures()
- plot_convergence_figures()


__Attributes__

- `fields (list) `:
       Names of dedalus tasks to pull from file 
- `trace_data (OrderedDict) `:
        Contains NumPy arrays of scalar traces from files

<a name=".plotpal.scalars.ScalarPlotter.__init__"></a>
### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initializes the scalar plotter.

__Arguments__

- __*args, **kwargs __: Additional keyword arguments for super().__init__()

<a name=".plotpal.scalars.ScalarPlotter.load_figures"></a>
### load\_figures

```python
 | load_figures(fig_list)
```

Loads ScalarFigures into the object, and parses them to see which 
fields must be read from file.

__Arguments__

- __fig_list (list) __: 
        The ScalarFigure objects to be plotted.

<a name=".plotpal.scalars.ScalarPlotter.plot_figures"></a>
### plot\_figures

```python
 | plot_figures(dpi=200)
```

Plot scalar traces vs. time

__Arguments__

- __dpi (int) __:
        image pixel density

<a name=".plotpal.scalars.ScalarPlotter.plot_convergence_figures"></a>
### plot\_convergence\_figures

```python
 | plot_convergence_figures(dpi=200)
```

Plot scalar convergence traces vs. time
Plotted is fractional difference of the value at a given time compared to the final value:

abs( 1 - time_trace/final_value), 

where final_value is the mean value of the last 10% of the trace data

__Arguments__

    dpi (int)
        image pixel density

