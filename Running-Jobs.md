# Job Setup
## Job setup is universal and needed regardless of whether you are running a single job or multiple jobs.
1. Navigate to the folder where you plan to run your jobs (e.g ~/compute/T.A.Y.L.O.R/JobsToRun)
2. Make sure that there is a template folder in the directory where you will run your jobs (e.g ~/compute/T.A.Y.L.O.R/JobsToRun/templates)
3. In your templates file you should have an input file and a slurm submission script. (You can copy them from the Test folder in the TSS directory)
4. Verify that they are named 'one.in' and 'test.sh'
5. Make sure that the input file and slurm submission script are up to date and have what you want in them.

# Running a job
Running a single job is a simple process
1. Start in your folder/directory where you want to run your jobs. 
2. Make a folder/directory for your job
3. Copy the input file and slurm submission script from templates into your jobs folder/directory
4. Make sure that your slurm submission script is up to date with the location and name of your files
5. In your directory you should have 3 files, the input file, the slurm submission script, and the xyz file of the molecule to find the transition state of.
6. Run the following SBATCH -C m8(or m9) <name of slurm script> 
7. Wait and reap your Transition State

# Running Multiple Jobs (a batch of jobs)
1. Make sure that you are in the directory that you want to run your jobs in.
2. Make sure all the .xyz files are in the directory.
3. Make sure that your input file and slurm script are up to date and how you want them
4. Run the command runTSSBatch
5. This will make a directory for each .xyz file and submit each of the jobs to the cluster. 
6. Once a job is done you can find the finished product(s) in the completed folder/directory of the specific job.

# Checking on a job
Each job produces a status file. At any time you can cat the status file to see the status of each of the conformers in the job. It will let you know whether it is running modred, transition state search, done, or killed do to invalid products. It is a simple command: cat status