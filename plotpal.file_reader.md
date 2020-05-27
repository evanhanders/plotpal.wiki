<a name=".plotpal.file_reader"></a>
# plotpal.file\_reader

<a name=".plotpal.file_reader.FileReader"></a>
### FileReader

```python
class FileReader()
```

A general class for reading and interacting with Dedalus output data.

Public Methods:
---------------
read_file

**Attributes**:

  -----------
  comm : mpi4py Comm
  The MPI communicator to use for parallel post-processing distribution
  distribution_comms : OrderedDict
  subdivided communicators based on desired processor distribution, split by sub_dirs
  file_lists : OrderedDict
  Contains lists of string paths to all files being processed for each dir in sub_dirs
  idle : OrderedDict
  A dict of bools. True if the local processor is not responsible for any files
  local_file_lists : OrderedDict
  lists of string paths to output files that this processor is responsible for reading, split by sub_dirs
  run_dir : str
  Path to root dedalus directory
  sub_dirs : list
  List of strings of subdirectories in run_dir to consider files in

<a name=".plotpal.file_reader.FileReader.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(run_dir, sub_dirs=['slices',], num_files=[None,], start_file=1, comm=MPI.COMM_WORLD, **kwargs)
```

Initializes the file reader.

**Arguments**:

  ----------
  run_dir : string
  As defined in class-level docstring
  sub_dirs : list, optional
  As defined in class-level docstring
  num_files : list, optional
  Number of files to read in each subdirectory. If None, read them all.
  start_file : integer, optional
  File number to start reading from (1 by default)
  comm : mpi4py Comm, optional
  As defined in class-level docstring
  **kwargs : Additional keyword arguments for the self._distribute_files() function.

<a name=".plotpal.file_reader.FileReader.read_file"></a>
#### read\_file

```python
 | read_file(file_name, bases=[], tasks=[])
```

Opens a dedalus file and reads out the specific bases and tasks.
Additionally reads the simulation time and write number of each write.

**Arguments**:

  ----------
  file_name : str
  string path to the file being opened
  bases : list, optional
  The names of the bases to pull from the file, e.g., 'x', 'z'
  tasks : list, optional
  The output tasks to pull from the file, e.g., 'vorticity', 'entropy'
  
  Outputs:
  --------
  out_bases : OrderedDict
  The desired bases. Dictionary keys are the elements of input list 'bases'
  out_tasks : OrderedDict
  The desired tasks. Dictionary keys are the elements of input list 'tasks'
  out_write_num : NumPy array
  The write number of each write in the file
  out_sim_time : NumPy array
  The simulation time of each write in the file

<a name=".plotpal.file_reader.SingleFiletypePlotter"></a>
### SingleFiletypePlotter

```python
class SingleFiletypePlotter()
```

An abstract class for plotters that only deal with a single directory of Dedalus data

**Attributes**:

  -----------
  fig_name : string
  Base name of output figures
  my_sync : Sync
  Keeps processes synchronized in the code even when some are idle
  out_dir : string
  Path to location where pdf output files are saved
  reader : FileReader
  A file reader for interfacing with Dedalus files

<a name=".plotpal.file_reader.SingleFiletypePlotter.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(root_dir, file_dir, fig_name, n_files=None, **kwargs)
```

Initializes the profile plotter.

**Arguments**:

  -----------
  root_dir : string
  Root file directory of output files
  file_dir : string
  subdirectory of root_dir where the data to make PDFs is contained
  fig_name : string
  As in class-level docstring
  n_files  : int, optional
  Number of files to process. If None, all of them.
  **kwargs : Additional keyword arguments for FileReader()

