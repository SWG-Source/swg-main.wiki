This information is useful for managing starting/stopping clusters from the command line. It is particularly useful when running a cluster across multiple physical machines as all of the TaskManager processes can get in-sync before starting up the cluster.

First, make sure autoStart is set to 0 under the TaskManager heading:

    [TaskManager]
    autoStart=0

Then, after starting the TaskManager process as normal it will wait for commands before starting up fully.

To manage the cluster simply type in one of the following commands and hit enter.

##Commands

### start
Starts the cluster.

### stop
Stops the cluster.

### exit
Kills the cluster if it is running, then terminates the TaskManager process.

### public
Sets the ConnectionServer to public

### private
Sets the ConnectionServer to private