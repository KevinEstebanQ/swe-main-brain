[[Microservices]]
# Factor 1: Code Base
always track changes in a Version control System, a codebase and an app have a one to one relationship.
 this is a change

## Factor 2: Dependencies
an app is only as reliable as it least reliable dependency, explicitly declare all dependencies

## Factor 3: Config
Keep everything that varies between deploys such as credential and service locations in config
keep separate from the code and store the config in env vars

# Factor 4: Backend Services
Do not distinguish between local and third-party services, all services should be accesses by an URL and credentials so that they can be swapped without editing the code


## Factor 5 Build, Release, Run
here we transform the code base into an EXE unit called a build and combine the build with configs so that it can be ran

## Factor 6: Processes
should be stateless and share nothing, do not share memory and filesystems so that persistent data store in backend service, store data centrally

## Factor 7: Port binding
Export services by port binding, export HTTP and other services

## Factor 8: concurrency
and app runs concurrent processes to scale the applications and processes remain stateless sot that they can be spun up without creating dependencies on other processes

## Factor 9: Disposability
apps shall require minimal process to start time and should gracefully terminate, this permits quick deployment and config changes and makes apps scalable
## Factor 10: Dev/Prod parity
minimize the differences between dev and prod environments

## Factor 11: Logs
app should not concern with storing logs, treat logs as an event stream, exec environments should capture aggregate and route logs to their destination

## Factor12 : admin processes
enable one-off app management processes and should be run across release using a codebase and config