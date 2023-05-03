---
## RELOG and HPC User Guide

**Assumption:** You have an NREL HPC account and you are entering from VS Code .

Let’s start!

### STEP 1: (Optional) Setup vscode with Eagle.

Install the Remote – SSH extension

Setup the ssh configuration file: F1 + Remote-SSH: Connect to Host + Add new SSH Host + ssh <username>@eagle.hpc.nrel.gov

Enter password

Here is a sample of my .ssh config file:

```
Host eagle.hpc.nrel.gov
  HostName eagle.hpc.nrel.gov
  User username

Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_rsa
```

Setup the terminal and vscode so it stops asking for password ((source)[https://wiki.uiowa.edu/display/hpcdocs/Setting+Up+Passwordless+Login]):

We need two files:

   `~/.ssh/id_rsa`

   `~/.ssh/id_rsa.pub`  

If you don't have these files, run the following in the terminal:

    `ssh-keygen -t rsa`

It will ask for a path to save the keys, just hit enter to leave it in the default location (unless you want to change it!).

Now run

    `ssh-copy-id -i ~/.ssh/id_rsa.pub username@eagle.nrel.gov`

### STEP 2: Load conda and create a new environment.

```
cd /projects/pvsoiling # Navigate to your project folder.
mkdir RELOG # Create a folder for your subproject.
module load conda # Activate conda
conda create -n RELOG python=3.9.4 # Create new environment.
conda activate RELOG # Activate the created environment, check this link in case Eagle does not recognize the name of you environment.
```

### STEP 3: Install necessary packages.

```
conda install jupyterlab
conda install pandas
conda install numpy
conda install matplotlib
conda install seaborn
conda install geopandas
```

### STEP 4: Load julia and install necessary packages.

```
module load julia
julia
using Pkg
Pkg.add(name="RELOG", version="0.5")
Pkg.update()
Pkg.add(name="Gurobi", version="0.11.3")
Pkg.add("JuMP")
```

### STEP 5: Copy your files to the project folder

In a NEW TERMINAL (not inside vs code and Eagle) copy the following line, with your specific paths. ADVICE: Have your input files such as the solver file and the what-if scenarios, and output files (just the necessary folders, i.e. one for the solver outputs and another one with the what-if scenarios) ready so you don’t have to manupulate these files through you Eagle session.
`scp -r local/computer/path/of/the/original/folder user@eagle.nrel.gov:/projects/allocatingproject/folder/where/copy/goes`

### STEP 6: Create the .sbatch file
Before running the job, it is necessary to create a job file that streamlines the files to run. You can also add useful commands to this file to get notifications when your run has started, when it is done, and if it has failed or. Here is an example of the one I use, mine is called file_batch.sbatch (the name can be anything!).

```
#!/usr/bin/bash

#SBATCH --mail-user=MACARENA.MENDEZRIBO@nrel.gov # User email address to receive notifications.
#SBATCH --mail-type=BEGIN,END,FAIL	# Send notifications when it begins, it ends and if it fails.
module load conda
module load julia
module load gurobi

julia Smallproblem_what-if.jl # Change this file for the scenario you want to run.
```

***Notes:***
Batch files commands start with a # are NOT comments, comments use three #.
Find more sample batch files here.

### STEP 7: Run the job with Eagle.

```
sbatch -A rice -t 60 -N 1 -p debug file_batch.sbatch
sbatch -A rice -t 300 -N 1 --mem=85248 -p standard file_batch.sbatch
```

* -A: project allocation, write the name of your project allocation folder instead of 'rice' 
* -t: time allocated for the run
* -N: number of nodes
* -p: debug (max -t 60 and max -N 2) or standard (limited by the allocated project).

Lastly, specify the batch file, in my case is file_batch.sbatch
It seems like the standard scenarios take around 50 minutes. What-if analysis are to be determined.

### STEP 8: Collect the output files and paste them outside Eagle for data processing.
This is a personal choice. For me, this is easier than doing data wrangling inside Eagle, this way I use jupyter notebook outside.

`scp -r user@eagle.nrel.gov:/projects/allocatingproject/folder/where/output/folder/is local/computer/path/of/copied/folder`


#### Useful how-to links: 
* [HPC Eagle Documentation](https://www.nrel.gov/hpc/eagle-system.html)
* [NREL HPC Github](https://nrel.github.io/HPC/Documentation/)
* [GitHub NREL HPC wiki](https://github.com/NREL/HPC/wiki/)
* [sbatch commands](https://slurm.schedmd.com/sbatch.html)
* [Commands to Monitor and Control Jobs on Eagle](https://www.nrel.gov/hpc/eagle-monitor-control-commands.html)
  

