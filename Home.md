# InsightAgent

InsightFinder agents can be used to monitor system performance on bare-metal machines, virtual machines and for docker containers.

The following types of agents are available:

    proc
    cgroup
    cadvisor
    docker_remote_api
    daemonset
    logFileReplay
    metricFileReplay
    collectd
    elasticsearch
    hypervisor
    
    

## Proc
Proc agent is used to monitor system metrics on bare metal machines or virtual machines.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/proc/README.md).

## Cgroup
Cgroup agent is used to monitor system metrics of docker containers using cgroups.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/cgroup/README.md).

## Cadvisor
Cadvisor agent is used to monitor system metrics of docker containers using the cadvisor docker container.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/cadvisor/README.md).

## Docker remote api
Docker remote api agent is used to monitor system metrics of docker containers using docker remote api.
For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/docker_remote_api/README.md).

## Daemonset
Daemonset agent is used to deploy insightfinder agent as kubernetes daemonset to monitor performance  metrics of docker containers. For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/daemonset/README.md).

## LogFileReplay
InsightFinder agent supports replay mode of json log files in which the data from the json file is read and sent to insightfinder server. For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/logFileReplay/README.md).

## MetricFileReplay
InsightFinder Agent supports replay mode of metric csv files in which the data from the csv file is read and sent to insightfinder server. For instructions click [here]
 (https://github.com/insightfinder/InsightAgent/blob/master/metricFileReplay/README.md).

## Collectd
InsightFinder agent can be used to monitor system performance metrics on bare metal machines or virtual machines using collectd. For instructions click [here](https://github.com/insightfinder/InsightAgent/tree/master/collectd)

## ElasticSearch
InsightFinder agent can be used to collect metrics from elasticsearch. For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/elasticsearch/README.md).

## Hypervisor
InsightFinder agent can be used to monitor system performance metrics of hypervisor hosts. For instructions click [here](https://github.com/insightfinder/InsightAgent/blob/master/hypervisor/README.md)


## Instructions to register a project in Insightfinder.com
* Go to the link https://insightfinder.com/
* Sign in with the user credentials or sign up for a new account.
* Go to Settings and Register for a project under "Insight Agent" tab.
* Give a project name, select appropriate Project Type. Click Register.
* Note down license key which is available in "User Account Information". To go to "User Account Information", click the userid on the top right corner.
