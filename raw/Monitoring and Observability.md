[[IBM backend]]
[[Instana]]

## Golden Signals
1. latency
	1.Requests:  Completed - sent
2. Traffic  
	1. demand for the services, not only users
	2. fine tune experience
	3. view by page or resource
3. Errors
	1. Fix before users are affected
	2. define critical errors
	3. understand system health
	4. track all errors
4. Saturation
	1. percentage of system use like CPU usage
	2. leads to optimizations for more or less resources

## Components of Monitoring
1. Metrics
	1. Collected Raw measurements of resources used
	2. insight in behavior of system
2. observability:
	1. Analyzing recognizing and understanding the data monitored
3. Alerting
	1. Responsive component, based on metrics.
	2. allow system disengagement
	3. defined situations
	4. responses are programmed
	5. bring human intervention 
## Trackable metrics
1. host-base
	1. CPU, Memory, Disk Space, Processes
2. Application
	1. Services, dependencies, components
3. Network and Connectivity
	1.Connectivity, error rates and packer loss, latency, bandwidth utilizations 
4. Server Pool
	1. Server pools, individual servers, collection of machines

## Synthetic monitoring
Operate like bots and check if the website works well, use network of checkpoints.
GOAL: ensure app is up and responding.
Monitors Availability and Responsiveness

### Process
1. Monitoring sends instruction to one of the checkpoints
2. checkpoint sends data back
3. monitoring system records the results, if it is an error then system requests test from other checkpoint
4. if error is thrown again then error confirmed
5. system throws an alert
## Types of monitoring
RUM (Real User Monitoring)
1. Passive, real users, uses JS, returns responsetimes, load times, errors, browser and locations
SM (Synthetic Monitoring)
2. Active, Tracks simulated user transactions, identifies and resolvers immediate problems
3. [[SM Tools]]: 

## Observability
infer internal state from external output
### pillars of observability
1. logs
	1. records of events in human readable form
	2. sequential record of what happened
2. metrics
	1. real time operating data, polling strategy
	2. numerical measurements of component health, high level view of system performance
	3. tracking trends over time
3. traces
	1. information pathways that follows a workflow
	2. indirect logic evaluation on individual components
	3. data from multiple components are chained together
	4. end to end workflow to id bottleneck
## Telemetry
[[OpentTelemetry]]