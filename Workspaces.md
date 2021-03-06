RosEasy operates on the concept of a workspace. Workspaces are a great way to organize design projects, and help keep track of which protocols were run at each step, input and output files, parameters, binary locations, and more. Workspaces can also be recursive, meaning you can have a workspace within a workspace. For example, a project with one design step and one validation step might have a folder structure that looks something like this:

<pre>
workspace.pkl # A file that tells RosEasy that this is a workspace.
inputs.pdb.gz # Typically the initial input file for the project

standard_params/ # Scripts and parameters that are copied over to every new RosEasy project.
# Includes scripts for protocols that are generally useful, such as FastDesign, FKIC, and Relax.
    fastdesign.py
    fkic.py
    ngk.py
    relax.py
    standard_picks.yml # For defining Pareto fronts.
    filters.py # Standard filters that can be applied to PyRosetta scripts.
    fragments.wts # A weights file specifically for fragment quality assessment.

project_params/
    resfile # If your script calls workspace.resfile, it will look here (and a few other places, documentation coming soon)
    loops # RosEasy also knows about loops files
    custom_fastdesign.py # You can modify standard scripts and place them here
    rsync_url # File that tells RosEasy where to push to/pull from if syncing between your local machine and a cluster, defined during setup.

01_designs/
    inputs/ # If empty, RosEasy uses input.pdb.gz for the initial designs.
    outputs/
        0000.pdb.gz
        0001.pdb.gz
        0002.pdb.gz
        0003.pdb.gz
    workspace.pkl # This folder is a sub-workspace
    12345.json # A file that keeps track of which inputs have already been submitted to the cluster.

02_validated_designs/
    inputs/
        0000.pdb.gz # symlink to an output from 01_designs
        0001.pdb.gz # symlink to another output from 01_designs
    outputs/ # Since this is a ValidationWorkspace, each input gets its own output subfolder.
        0000/
            0000_000.pdb.gz
            0000_001.pdb.gz
        0001/
            0001_000.pdb.gz
            0001_001.pdb.gz
    workspace.pkl
</pre>

RosEasy knows about all of these files, helping it do things like submit jobs, track protocols, and filter designs from one step to the next.