# InsightAgent

InsightFinder agents can be used to monitor system performance on bare-metal machines, virtual machines and for Docker containers.

The following types of agents are available:

    AWS EC2
    cAdvisor 
    cgroup (Linux control groups)
    collectd (requires collectd agent)
    daemonset
    DataDog
    Docker Remote API
    Elasticsearch/ELK
    hypervisor (VMware)
    jolokia
    Kafka (storage adapter
    KVM
    Log File Replay
    Log Streaming (requires td-agent)
    Metric FileReplay
    New Relic
    /proc
    Splunk 
    

## cAdvisor
cAdvisor agent is used to monitor system metrics of Docker containers using the cAdvisor Docker container.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/cadvisor/README.md).

## cgroup
cgroup agent is used to monitor system metrics of processes using Linux control groups.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/cgroup/README.md).

## collectd
InsightFinder agent can be used to monitor system performance metrics on bare metal machines or virtual machines using collectd agent with its CSV plugin. For instructions click [here](https://github.com/insightfinder/InsightAgent/tree/master/collectd)

## daemonset
Daemonset agent is used to deploy Insight Agent as a Kubernetes daemonset to monitor performance  metrics of Docker containers. For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/daemonset/README.md).

## Docker Remote API
This agent is used to monitor system metrics of Docker containers using Docker's Remote API.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/docker_remote_api/README.md).

## Elasticsearch/ELK
InsightFinder agent can be used to collect metrics from Elasticsearch. For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/elasticsearch/README.md).

## Log File Replay
InsightFinder agent supports replay mode of JSON log files in which the file is read and sent to the InsightFinder server. For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/logFileReplay/README.md).

## Metric File Replay
InsightFinder Agent supports replay mode of metric CSV files in which the file is read and the contents sent to the InsightFinder server. For instructions click [here]
 (https://github.com/insightfinder/InsightAgent/blob/master/metricFileReplay/README.md).

## Proc
Proc agent is used to monitor system metrics on bare metal machines or virtual machines.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/proc/README.md).


## Instructions to register a project in Insightfinder.com
* Go to the link https://insightfinder.com/
* Sign in with the user credentials or sign up for a new account.
* Go to Settings and Register for a project under "Insight Agent" tab.
* Give a project name, select appropriate Project Type. Click Register.
* Note down license key which is available in "User Account Information". To go to "User Account Information", click the userid on the top right corner.
