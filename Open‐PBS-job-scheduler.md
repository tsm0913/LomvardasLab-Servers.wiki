1. Add to your environment (should already be done on user creation).
```bash
echo "source /etc/profile.d/pbs.sh" >> ~/.bashrc
```

2. Create a job script with the relevant information:
```bash
#!/bin/bash
#PBS -N MyJobName          # Job name
#PBS -l select=1:ncpus=4   # Request 1 node with 4 CPUs
#PBS -l walltime=01:00:00  # Maximum runtime (1 hour)
#PBS -o my_job_output.txt  # Standard output file
#PBS -e my_job_error.txt   # Standard error file
#PBS -m abe                # Send email on abort, begin, and end
#PBS -M your_email@example.com  # Email address for notifications

# Load any required modules (if applicable)
# module load python/3.8

# Change to the directory where the job was submitted
cd $PBS_O_WORKDIR

# Commands to execute
echo "Starting job on $(hostname)"
sleep 60
echo "Job completed"
```

3. Submit the job request:
```bash
qsub <JOB_SCRIPT>.pbs
``` 