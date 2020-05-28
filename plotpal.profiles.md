<a name=".plotpal.profiles"></a>
# plotpal.profiles

<a name=".plotpal.profiles.ProfileColormesh"></a>
## ProfileColormesh

```python
class ProfileColormesh():
 |  ProfileColormesh(field, basis='z', cmap='RdBu_r', pos_def=False)
```

A struct containing information about a profile colormesh plot

__Attributes__

- `field (string) `:
        The profile task name
- `basis (string) `:
        The dedalus basis name that the profile spans
- `cmap  (string) `:
        The matplotlib colormap to plot the colormesh with
- `pos_def (bool) `:
        If True, profile is positive definite and colormap should span from max/min to zero.

<a name=".plotpal.profiles.AveragedProfile"></a>
## AveragedProfile

```python
class AveragedProfile():
 |  AveragedProfile(field, avg_writes, basis='z')
```

A struct containing information about an averaged profile line plot 

__Attributes__

- `field (string) `:
        The profile task name
- `avg_writes (int) `:
        The number of output writes to average the profile over
- `basis (string) `:
        The dedalus basis name that the profile spans

<a name=".plotpal.profiles.ProfilePlotter"></a>
## ProfilePlotter

```python
class ProfilePlotter(SingleFiletypePlotter)
```

A class for plotting 1D profiles of dedalus output. 

Profiles can be plotted in two ways:
    1. Colormesh plots of profile evolution over time
    2. Line plots of time-averaged profiles vs. the profile's dedalus basis

__Public Methods__

- __init__()
- add_colormesh()
- add_profile()
- get_profiles()
- plot_colormeshes()
- plot_avg_profiles()

__Attributes__

- `avg_profs (list) `:
        A list of AveragedProfiles objects
- `colormeshes (list) `:
        A list of ProfileColormesh objects

<a name=".plotpal.profiles.ProfilePlotter.__init__"></a>
### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initializes the profile plotter.

__Arguments__

- __*args, **kwargs __: Additional keyword arguments for super().__init__()

<a name=".plotpal.profiles.ProfilePlotter.add_colormesh"></a>
### add\_colormesh

```python
 | add_colormesh(*args, **kwargs)
```

Add a colormesh object to the list of colormeshes to plot

<a name=".plotpal.profiles.ProfilePlotter.add_profile"></a>
### add\_profile

```python
 | add_profile(*args, **kwargs)
```

Add an averaged profile object to the list of profiles to plot

<a name=".plotpal.profiles.ProfilePlotter.get_profiles"></a>
### get\_profiles

```python
 | get_profiles(tasks, bases)
```

Take advantage of MPI processes to read files more quickly, then 
broadcast them across the processor mesh so that all processes have
the full profile data vs. time.

__Arguments__

- __tasks (list) __:
        list of dedalus task names to get
- __bases (list) __:
        list of dedalus bases to get

__Outputs __

- OrderedDict[NumPy arrays] :
    Contains NumPy arrays (of size num_writes x len(basis)) of all desired profiles
- OrderedDict[NumPy arrays] :
    Contains NumPy arrays containing requested basis grids.
- NumPy array[Float] :
    Contains the sim_time of each profile write.

<a name=".plotpal.profiles.ProfilePlotter.plot_colormeshes"></a>
### plot\_colormeshes

```python
 | plot_colormeshes(dpi=600, **kwargs)
```

Plot all tracked profile colormesh plots

__Arguments__

- __dpi (int) __:
        Image pixel density
- __**kwargs __: Additional keyword arguments for ColorbarPlotGrid()

<a name=".plotpal.profiles.ProfilePlotter.plot_avg_profiles"></a>
### plot\_avg\_profiles

```python
 | plot_avg_profiles(dpi=200, **kwargs)
```

Time-average and plot all specified tracked profiles.

__Arguments__

- __dpi (int) __:
        Image pixel density
- __**kwargs __: Additional keyword arguments for PlotGrid()

