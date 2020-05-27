<a name=".plotpal.scalars"></a>
# plotpal.scalars

<a name=".plotpal.scalars.ScalarFigure"></a>
### ScalarFigure

```python
class ScalarFigure(PlotGrid)
```

A simple extension of the PlotGrid class tailored specifically for scalar line traces.

Scalar traces are put on panels, which are given integer indices.
Panel 0 is the axis subplot to the upper left, and panel indices increase to the
right, and downwards, like reading a book.

Public Methods:
---------------
add_field

Additional Attributes:
----------------------
panels : list
a list of ordered keys to the plot grid's axes dictionary
panel_fields : list
a list of lists. Each panel has a list of strings that are displayed on that panel.
fig_name : string
an informative string that says what this figure shows

<a name=".plotpal.scalars.ScalarFigure.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(*args, fig_name=None, **kwargs)
```

Initialize the object

Arguments
---------
fig_name : string
    As described in the class docstring
*args, **kwargs : additional args and keyword arguments for the parent class

<a name=".plotpal.scalars.ScalarFigure.add_field"></a>
#### add\_field

```python
 | add_field(panel, field, log=False)
```

Add a field to a specified panel

**Arguments**:

  ----------
  panel : int
  The panel index to add this field to
  field : string
  Name of dedalus task to plot on this panel
  log : bool, optional
  If True, log-scale the y-axis of the plot

<a name=".plotpal.scalars.ScalarPlotter"></a>
### ScalarPlotter

```python
class ScalarPlotter(SingleFiletypePlotter)
```

A class for plotting traces of scalar values from dedalus output.

Public Methods:
---------------
load_figures
plot_figures
plot_convergence_figures


Additional Attributes:
----------------------
fields : list
Names of dedalus tasks to pull from file
trace_data : OrderedDict
Contains NumPy arrays of scalar traces from files

<a name=".plotpal.scalars.ScalarPlotter.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initializes the scalar plotter.

**Arguments**:

  -----------
  *args, **kwargs : Additional keyword arguments for super().__init__()

<a name=".plotpal.scalars.ScalarPlotter.load_figures"></a>
#### load\_figures

```python
 | load_figures(fig_list)
```

Loads ScalarFigures into the object, and parses them to see which
fields must be read from file.

**Arguments**:

  ----------
  fig_list : list
  The ScalarFigure objects to be plotted.

<a name=".plotpal.scalars.ScalarPlotter.plot_figures"></a>
#### plot\_figures

```python
 | plot_figures(dpi=200)
```

Plot scalar traces vs. time

Arguments
---------
dpi : int
    image pixel density

<a name=".plotpal.scalars.ScalarPlotter.plot_convergence_figures"></a>
#### plot\_convergence\_figures

```python
 | plot_convergence_figures(dpi=200)
```

Plot scalar convergence traces vs. time
Plotted is fractional difference of the value at a given time compared to the final value:

abs( 1 - time_trace/final_value), 

where final_value is the mean value of the last 10% of the trace data

Arguments
---------
dpi : int
    image pixel density

