<a name=".plotpal.pdfs"></a>
# plotpal.pdfs

<a name=".plotpal.pdfs.PdfPlotter"></a>
### PdfPlotter

```python
class PdfPlotter(SingleFiletypePlotter)
```

A class for plotting probability distributions of a dedalus output.

PDF plots are currently implemented for 2D slices and 3D volumes.
When one axis is represented by polynomials that exist on an uneven basis (e.g., Chebyshev),
that basis is evenly interpolated to avoid skewing of the distribution by uneven grid sampling.

Public Methods:
---------------
calculate_pdfs
plot_pdfs


Additional Attributes:
----------------------
pdfs : OrderedDict
Contains PDF data (x, y, dx)
pdf_stats : OrderedDict
Contains scalar stats for the PDFS (mean, stdev, skew, kurtosis)

<a name=".plotpal.pdfs.PdfPlotter.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(*args, **kwargs)
```

Initializes the PDF plotter.

**Arguments**:

  -----------
  *args, **kwargs : Additional keyword arguments for super().__init__()

<a name=".plotpal.pdfs.PdfPlotter.calculate_pdfs"></a>
#### calculate\_pdfs

```python
 | calculate_pdfs(pdf_list, bins=100, threeD=False, **kwargs)
```

Calculate probability distribution functions of the specified tasks.

**Arguments**:

  ----------
  pdf_list : list
  The names of the tasks to create PDFs of
  bins : int, optional
  The number of bins the PDF should have
  **kwargs : additional keyword arguments for the self._get_interpolated_slices() function.

<a name=".plotpal.pdfs.PdfPlotter.plot_pdfs"></a>
#### plot\_pdfs

```python
 | plot_pdfs(dpi=150, **kwargs)
```

Plot the probability distribution functions and save them to file.

**Arguments**:

  ----------
  dpi : int, optional
  Pixel density of output image.
  **kwargs : additional keyword arguments for PlotGrid()

