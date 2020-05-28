<a name=".plotpal.pdfs"></a>
# plotpal.pdfs

<a name=".plotpal.pdfs.PdfPlotter"></a>
## PdfPlotter

```python
class PdfPlotter(SingleFiletypePlotter)
```

A class for plotting probability distributions of a dedalus output.

PDF plots are currently implemented for 2D slices and 3D volumes. 
When one axis is represented by polynomials that exist on an uneven basis (e.g., Chebyshev),
that basis is evenly interpolated to avoid skewing of the distribution by uneven grid sampling.

__Public Methods__

- __init__()
- calculate_pdfs()
- plot_pdfs()

__Additional Attributes__

    pdfs (OrderedDict) :
        Contains PDF data (x, y, dx)
    pdf_stats (OrderedDict) :
        Contains scalar stats for the PDFS (mean, stdev, skew, kurtosis)

<a name=".plotpal.pdfs.PdfPlotter.__init__"></a>
### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initializes the PDF plotter.

__Arguments__

- __*args, **kwargs __: Additional keyword arguments for super().__init__()  (see file_reader.py)

<a name=".plotpal.pdfs.PdfPlotter.calculate_pdfs"></a>
### calculate\_pdfs

```python
 | calculate_pdfs(pdf_list, bins=100, threeD=False, bases=['x', 'z'], **kwargs)
```

Calculate probability distribution functions of the specified tasks.

__Arguments__

- __pdf_list (list) __:
        The names of the tasks to create PDFs of
- __bins (int, optional) __:
        The number of bins the PDF should have
- __threeD (bool, optional) __:
        If True, find PDF of a 3D volume
- __bases (list, optional) __:
        A list of strings of the bases over which the simulation information spans. 
        Should have 2 elements if threeD is false, 3 elements if threeD is true.
- __**kwargs __: additional keyword arguments for the self._get_interpolated_slices() function.

<a name=".plotpal.pdfs.PdfPlotter.plot_pdfs"></a>
### plot\_pdfs

```python
 | plot_pdfs(dpi=150, **kwargs)
```

Plot the probability distribution functions and save them to file.

__Arguments__

- __dpi (int, optional) __:
        Pixel density of output image.
- __**kwargs __: additional keyword arguments for PlotGrid()

