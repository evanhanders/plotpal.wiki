<a name=".plotpal.asymmetries"></a>
# plotpal.asymmetries

<a name=".plotpal.asymmetries.AsymmetryPlotter"></a>
### AsymmetryPlotter

```python
class AsymmetryPlotter(SingleFiletypePlotter)
```

A class for plotting 1D profiles that help understand asymmetries.

1D profiles are made from 2D slices.
For each slice, 2 profiles are made: one where a provided "mask" is positive,
the other where the provided mask is negative.

Example: Produces a profile of Temperature vs. height,
but creates one profile where velocity is positive, and another where it is negative.

Public Methods:
---------------
calculate_profiles
plot_profiles

**Attributes**:

  -----------
  profs   :   OrderedDict
  A dictionary of the produced asymmetric profiles and the masks used to make them.

<a name=".plotpal.asymmetries.AsymmetryPlotter.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initializes the PDF plotter.

**Arguments**:

  -----------
  *args, **kwargs : Additional keyword arguments for super().__init__()

<a name=".plotpal.asymmetries.AsymmetryPlotter.calculate_profiles"></a>
#### calculate\_profiles

```python
 | calculate_profiles(prof_list, mask_list, avg_axis=0, basis='z', **kwargs)
```

Calculate asymmetry profiles for specified task.

Given a 2D slice to make a profile out of (p), as well as a 2D slice for masking that profile (m), create two profiles:
1. p where m >= 0
2. p where m <  0
Then average that 2D slice over the basis that isn't specified

**Arguments**:

  ----------
  prof_list : list
  The names of the tasks to create profiles of
  mask_list : list
  The names of tasks to use as masks
  avg_axis : int
  The axis over which to take the average to go from 2D -> 1D profile
  basis : string
  The Dedalus basis which the profile varies against
  **kwargs : dict
  additional keyword arguments for the self._get_interpolated_slices() function.

<a name=".plotpal.asymmetries.AsymmetryPlotter.plot_profiles"></a>
#### plot\_profiles

```python
 | plot_profiles(dpi=150, **kwargs)
```

Plot the asymmetric profiles and save to file

**Arguments**:

  ----------
  dpi : int, optional
  Pixel density of output image.
  **kwargs : dict
  additional keyword arguments for PlotGrid()

