RosEasy is designed such that any Rosetta workflow, whether it's made using RosettaScripts, PyRosetta, or bash, is compatible with minor modifications. The basic requirements for compatibility are that your script must either be written in Python or be called by Python, you must have a get_workspace() function in your script (detailed below), and if you are submitting your jobs to a cluster, you must include a few lines of code to help you figure out which input file goes with which task number.


### tl;dr

Add this to the top of your script:
<pre>
from roseasy import pipeline  
def get_workspace(root_dir, step):  
    return pipeline.DesignWorkspace(root_dir, step) 

from roseasy import big_jobs
workspace, job_info = big_jobs.initiate()
test_run = job_info.get('test_run', False) # Optional
pdbpath = workspace.input_path(job_info)

import os
if not os.path.exists(workspace.output_prefix(job_info)):
    os.mkdir(workspace.output_prefix(job_info))
outpath = workspace.output_path(job_info)
</pre>
Use `pdbpath` and `outpath` to tell your script which input and output to use.
Replace DesignWorkspace with ValidationWorkspace if you want each input to get its own output folder.

### get_workspace()

The `get_workspace()` function merely tells RosEasy's submission command which type of workspace to create for your script. The two types of workspaces currently available are `DesignWorkspace` and `ValidationWorkspace`. DesignWorkspaces are, as the name would imply, intended for scripts where the sequence changes, and therefore it does not matter which input produced the output file. Therefore, DesignWorkspaces place all output files in a single output folder. ValidationWorkspaces, on the other hand, are intended for scripts where the input file _does_ matter, such as when predicting the structure of many different designs. Therefore, ValidationWorkspaces place each output pdb into an output subfolder named after their input file.

To define which type of workspace your script uses, place one of the following code blocks somewhere in your script:

**DesignWorkspace**  
<pre>
from roseasy import pipeline  
def get_workspace(root_dir, step):  
    return pipeline.DesignWorkspace(root_dir, step)  
</pre>

**ValidationWorkspace**  
<pre>
from roseasy import pipeline  
def get_workspace(root_dir, step):  
    return pipeline.ValidationWorkspace(root_dir, step)  
</pre>


### Determining input and output paths

Often, you will have multiple input files for a highly parallelized job. Therefore, before you run your Rosetta, PyRosetta, or RosettaScripts code, you need to use the task ID, provided by your cluster's job distributor, to figure out which input file to use for a given run. RosEasy handles this automatically, but requires you to insert the following lines into your script:

<pre>
from roseasy import big_jobs
workspace, job_info = big_jobs.initiate()
test_run = job_info.get('test_run', False) # Optional
pdbpath = workspace.input_path(job_info)
</pre>

You will also want to provide your script with a RosEasy-approved output path, which can be done with the following lines of code:
<pre>
import os
if not os.path.exists(workspace.output_prefix(job_info)):
    os.mkdir(workspace.output_prefix(job_info))
outpath = workspace.output_path(job_info)
</pre>

Now all you need to do is feed `pdbpath` and `outpath` into your currently working script, and you should be good to go!

### Putting it all together

Say you have a script that requires a DesignWorkspace, and you have a python file with the following code (**you can copy this part verbatim if you want)**:
<pre>
from roseasy import pipeline  
def get_workspace(root_dir, step):  
    return pipeline.DesignWorkspace(root_dir, step) 

from roseasy import big_jobs
workspace, job_info = big_jobs.initiate()
test_run = job_info.get('test_run', False) # Optional
pdbpath = workspace.input_path(job_info)

import os
if not os.path.exists(workspace.output_prefix(job_info)):
    os.mkdir(workspace.output_prefix(job_info))
outpath = workspace.output_path(job_info)
</pre>

What now? If you are using PyRosetta, the rest of your code can go below, making sure to import your pose from `pdbpath` and, once your code has run, dump your pose file to `outpath` using `pose.dump_pdb(outpath)`.

If you are using RosettaScripts, simply call it from within Python, using `pdbpath` and `outpath`:
<pre>
import subprocess
output = subprocess.check_output(['/path/to/rosetta_scripts.linuxgccrelease', '-s', pdbpath, '-o', outpath, '-parser:protocol', '/path/to/protocol.xml'])
</pre>