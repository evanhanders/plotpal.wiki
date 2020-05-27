<a name=".plotpal"></a>
# plotpal

A collection of matplotlib- and h5py-based plotting procedures.

Classes:
--------
    AsymmetryPlotter : asymmetries.py
        Creates 1D profiles based on 2D slices to help understand simulation asymmetries.
    FileReader : file_reader.py
        Reads and interacts with Dedalus output data.
    SingleFiletypePlotter : file_reader.py
        An abstract class which plotters can inherit to properly access a set of simulation files.
    PdfPlotter : pdfs.py
        Plots probability distribution functions from 2D or 3D Dedalus data.
    PlotGrid : plot_grid.py
        Creates a matplotlib figure with a specific even grid of axes subplots.
    ColorbarPlotGrid : plot_grid.py
        Like PlotGrid, but with colorbars.
    ProfileColormesh : profiles.py
        A struct containing info for plotting a profile vs time colormesh.
    AveragedProfile : profiles.py
        A struct containing info for plotting time-averaged 1D profiles.
    ProfilePlotter : profiles.py
        Plots time-averaged 1D profiles or colormaps of profiles vs time.
    ScalarFigure : scalars.py
        Extends PlotGrid for the specific case of line traces.
    ScalarPlotter : scalars.py
        Plots 1D traces of the value of a scalar vs time.
    Colormesh : slices.py
        A struct containing infor for plotting a 2D colormesh plot from a Dedalus simulation slice.
    SlicePlotter : slices.py
        Plots 2D colormaps of 2D simulation data slices.
    MultiRunSlicePlotter : slices.py
        Plots 2D colormaps of 2D simulation data from multiple simulations.

# Table of Contents

* [plotpal](#.plotpal)
* [plotpal.profiles](#.plotpal.profiles)
  * [ProfileColormesh](#.plotpal.profiles.ProfileColormesh)
  * [AveragedProfile](#.plotpal.profiles.AveragedProfile)
  * [ProfilePlotter](#.plotpal.profiles.ProfilePlotter)
    * [\_\_init\_\_](#.plotpal.profiles.ProfilePlotter.__init__)
    * [add\_colormesh](#.plotpal.profiles.ProfilePlotter.add_colormesh)
    * [add\_profile](#.plotpal.profiles.ProfilePlotter.add_profile)
    * [get\_profiles](#.plotpal.profiles.ProfilePlotter.get_profiles)
    * [plot\_colormeshes](#.plotpal.profiles.ProfilePlotter.plot_colormeshes)
    * [plot\_avg\_profiles](#.plotpal.profiles.ProfilePlotter.plot_avg_profiles)
* [plotpal.file\_reader](#.plotpal.file_reader)
  * [FileReader](#.plotpal.file_reader.FileReader)
    * [\_\_init\_\_](#.plotpal.file_reader.FileReader.__init__)
    * [read\_file](#.plotpal.file_reader.FileReader.read_file)
  * [SingleFiletypePlotter](#.plotpal.file_reader.SingleFiletypePlotter)
    * [\_\_init\_\_](#.plotpal.file_reader.SingleFiletypePlotter.__init__)
* [plotpal.plot\_grid](#.plotpal.plot_grid)
  * [PlotGrid](#.plotpal.plot_grid.PlotGrid)
    * [\_\_init\_\_](#.plotpal.plot_grid.PlotGrid.__init__)
    * [full\_row\_ax](#.plotpal.plot_grid.PlotGrid.full_row_ax)
    * [full\_col\_ax](#.plotpal.plot_grid.PlotGrid.full_col_ax)
  * [ColorbarPlotGrid](#.plotpal.plot_grid.ColorbarPlotGrid)
    * [\_\_init\_\_](#.plotpal.plot_grid.ColorbarPlotGrid.__init__)
    * [full\_row\_ax](#.plotpal.plot_grid.ColorbarPlotGrid.full_row_ax)
    * [full\_col\_ax](#.plotpal.plot_grid.ColorbarPlotGrid.full_col_ax)
* [plotpal.scalars](#.plotpal.scalars)
  * [ScalarFigure](#.plotpal.scalars.ScalarFigure)
    * [\_\_init\_\_](#.plotpal.scalars.ScalarFigure.__init__)
    * [add\_field](#.plotpal.scalars.ScalarFigure.add_field)
  * [ScalarPlotter](#.plotpal.scalars.ScalarPlotter)
    * [\_\_init\_\_](#.plotpal.scalars.ScalarPlotter.__init__)
    * [load\_figures](#.plotpal.scalars.ScalarPlotter.load_figures)
    * [plot\_figures](#.plotpal.scalars.ScalarPlotter.plot_figures)
    * [plot\_convergence\_figures](#.plotpal.scalars.ScalarPlotter.plot_convergence_figures)
* [plotpal.asymmetries](#.plotpal.asymmetries)
  * [AsymmetryPlotter](#.plotpal.asymmetries.AsymmetryPlotter)
    * [\_\_init\_\_](#.plotpal.asymmetries.AsymmetryPlotter.__init__)
    * [calculate\_profiles](#.plotpal.asymmetries.AsymmetryPlotter.calculate_profiles)
    * [plot\_profiles](#.plotpal.asymmetries.AsymmetryPlotter.plot_profiles)
* [plotpal.slices](#.plotpal.slices)
  * [Colormesh](#.plotpal.slices.Colormesh)
  * [SlicePlotter](#.plotpal.slices.SlicePlotter)
    * [\_\_init\_\_](#.plotpal.slices.SlicePlotter.__init__)
    * [setup\_grid](#.plotpal.slices.SlicePlotter.setup_grid)
    * [add\_colormesh](#.plotpal.slices.SlicePlotter.add_colormesh)
    * [plot\_colormeshes](#.plotpal.slices.SlicePlotter.plot_colormeshes)
  * [MultiRunSlicePlotter](#.plotpal.slices.MultiRunSlicePlotter)
    * [setup\_grid](#.plotpal.slices.MultiRunSlicePlotter.setup_grid)
    * [add\_colormesh](#.plotpal.slices.MultiRunSlicePlotter.add_colormesh)
    * [plot\_colormeshes](#.plotpal.slices.MultiRunSlicePlotter.plot_colormeshes)
* [plotpal.pdfs](#.plotpal.pdfs)
  * [PdfPlotter](#.plotpal.pdfs.PdfPlotter)
    * [\_\_init\_\_](#.plotpal.pdfs.PdfPlotter.__init__)
    * [calculate\_pdfs](#.plotpal.pdfs.PdfPlotter.calculate_pdfs)
    * [plot\_pdfs](#.plotpal.pdfs.PdfPlotter.plot_pdfs)
* [plotpal.generate\_documentation](#.plotpal.generate_documentation)