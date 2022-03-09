# Non-interactive batch job submission

## HTCondor

[Updated but details to come]
condorbatchscript.sh
condor.sub

## Slurm

[To be added after testing]

# Persistent sessions for running interactive jobs 

When connecting to LXPLUS, RockFish, or a similar site, you can use screen or tmux to make sure that your session continues to run long after disconnecting. tmux is recommended for user convenience and various features on these clusters.

It is useful to have a consistent and dependable way to keep track of your ssh nodes so that you have a history of where you left your remote sessions. Our suggested method is to add these lines to your ```~/.bashrc``` (or equivalent .zshrc, etc) file in your home directory:
```
if [ $TERM != "dumb" ]; then
	cur_DATE=$(date)
	cur_HOST=$(hostname)
	echo $cur_DATE" "$cur_HOST >> ~/lastlogin
fi
```
Doing so will append your login node to the file ```~/lastlogin``` every time you connect. Executing ```tail ~/lastlogin``` will recall your most recent connections so that you can find and reattach your active tmux session. 

However, when running multiple jobs or running particularly long-lasting jobs, we recommend utilizing our batch submission method detailed above. Keep in mind that verbose log files and all subtrees are saved while each job is running, so you should have no problem debugging or recovering partially processed data, even in the case that your batch jobs fail while running non-interactively.

### LXPLUS

For LXPLUS it is suitable to ```ssh [user]@lxplus333@cern.ch```, for example, to specify node 333.

### RockFish

For RockFish, you must ```ssh [user]@login.rockfish.jhu.edu``` and then once logged in, ```ssh login03```, for example, to connect to node 3.

The RockFish cluster does not yet have CMSSW available, but ... [More to come]

# Setting up a compatible environment on a generic system

## Cluster

[Container instructions to come after testing]

## Local machine

[Container instructions to come after testing]