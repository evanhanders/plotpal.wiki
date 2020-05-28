<a name=".plotpal.file_reader"></a>
# plotpal.file\_reader

<a name=".plotpal.file_reader.FileReader"></a>
## FileReader

```python
class FileReader()
```

A general class for reading and interacting with Dedalus output data.

__Public Methods__

- __init__()
- read_file()

__Attributes__

- `comm (mpi4py Comm) `:
        The MPI communicator to use for parallel post-processing distribution
- `distribution_comms (OrderedDict) `:
        subdivided communicators based on desired processor distribution, split by sub_dirs
- `file_lists (OrderedDict) `:
        Contains lists of string paths to all files being processed for each dir in sub_dirs
- `idle (OrderedDict) `:
        A dict of bools. True if the local processor is not responsible for any files
- `local_file_lists (OrderedDict) `:
        lists of string paths to output files that this processor is responsible for reading, split by sub_dirs
- `run_dir (str) `:
        Path to root dedalus directory
- `sub_dirs (list) `:
        List of strings of subdirectories in run_dir to consider files in

<a name=".plotpal.file_reader.FileReader.__init__"></a>
### \_\_init\_\_

```python
 | __init__(run_dir, sub_dirs=['slices',], num_files=[None,], start_file=1, comm=MPI.COMM_WORLD, **kwargs)
```

Initializes the file reader.

__Arguments__

- __run_dir (str) __:
    As defined in class-level docstring
- __sub_dirs (list, optional) __:
    As defined in class-level docstring
- __num_files (list, optional) __:
    Number of files to read in each subdirectory. If None, read them all.
- __start_file (int, optional) __:
    File number to start reading from (1 by default)
- __comm (mpi4py Comm, optional) __:
    As defined in class-level docstring
- __**kwargs (dict) __: 
    Additional keyword arguments for the self._distribute_files() function.

<a name=".plotpal.file_reader.FileReader.read_file"></a>
### read\_file

```python
 | read_file(file_name, bases=[], tasks=[])
```

Opens a dedalus file and reads out the specific bases, tasks, write numbers, and times.

__Arguments__

- __file_name (str) __: 
    string path to the file being opened
- __bases (list, optional) __: 
    The names of the bases to pull from the file, e.g., 'x', 'z'
- __tasks (list, optional) __: 
    The output tasks to pull from the file, e.g., 'vorticity', 'entropy'

__Outputs __

- OrderedDict (NumPy Array) : 
    The desired bases. Dictionary keys are the elements of input list 'bases'
- OrderedDict (NumPy Array) : 
    The desired tasks. Dictionary keys are the elements of input list 'tasks'
- NumPy Array (Float): 
    The write number of each write in the file
- NumPy Array (Float) : 
    The simulation time of each write in the file

<a name=".plotpal.file_reader.SingleFiletypePlotter"></a>
## SingleFiletypePlotter

```python
class SingleFiletypePlotter()
```

An abstract class for plotters that only deal with a single directory of Dedalus data

__Attributes__

- `fig_name (str) `: 
        Base name of output figures
- `my_sync (Sync) `: 
        Keeps processes synchronized in the code even when some are idle
- `out_dir (str) `: 
        Path to location where pdf output files are saved
- `reader (FileReader) `:  
        A file reader for interfacing with Dedalus files

<a name=".plotpal.file_reader.SingleFiletypePlotter.__init__"></a>
### \_\_init\_\_

```python
 | __init__(root_dir, file_dir, fig_name, n_files=None, **kwargs)
```

Initializes the profile plotter.

__Arguments__

- __root_dir (str) __: 
        Root file directory of output files
- __file_dir (str) __: 
        subdirectory of root_dir where the data to make PDFs is contained
- __fig_name (str) __: 
        As in class-level docstring
- __n_files  (int, optional) __:
        Number of files to process. If None, all of them.
- __kwargs (dict) __: 
        Additional keyword arguments for FileReader()

<a name=".plotpal.file_reader.SingleFiletypePlotter.set_read_fields"></a>
### set\_read\_fields

```python
 | set_read_fields(bases, tasks)
```

Sets the values of current_bases and current_tasks attributes

__Arguments__

- __bases (list) __:
        The names of the dedalus bases to grab from each file
- __tasks (list) __:
        The names of the dedalus tasks to grab from each file

<a name=".plotpal.file_reader.SingleFiletypePlotter.files_remain"></a>
### files\_remain

```python
 | files_remain(*args)
```

For use in looping over all Dedalus output files.

__Usage__

    while plotter.files_remain(['z',], ['T', 'w']):
        data = plotter.read_next_file()

__Arguments__

- __args (tuple) __:
        arguments to pass through to set_read_fields() function.

__Returns__

`boolean `:
        True if there are more files to read, otherwise false.

<a name=".plotpal.file_reader.SingleFiletypePlotter.read_next_file"></a>
### read\_next\_file

```python
 | read_next_file()
```

A wrapper for the FileReader.read_file() function which reads the "next" file.

Intended to be used in a while loop with the files_remain() function.

__Returns__

`tuple[bases, tasks, write_nums, sim_times] `:
        Data on the tracked bases and tasks from the file.
        Also returns the output write numbers and the simulation times.

