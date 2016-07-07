# InsightAgent

InsightFinder agents can be used to monitor system performance on bare-metal machines, virtual machines and for docker containers.

The following types of agents are available:

    proc
    docker_remote_api
    cgroup
    cadvisor
    daemonset
    file replay

## Proc
Proc agent is used to monitor system performance metrics on bare metal machines or virtual machines.
For instructions click [here](https://github.com/insightfinder/InsightAgent/wiki/Proc)

## Docker remote api
Docker remote api agent is used to monitor performance metrics of docker containers using docker remote api.
For instructions click [here](https://github.com/insightfinder/InsightAgent/wiki/Docker-Remote-Api)

## Cgroup
Cgroup agent is used to monitor performance metrics of docker containers using cgroups.
For instructions click [here](https://github.com/insightfinder/InsightAgent/wiki/Cgroup)

## Cadvisor
Cadvisor agent is used to monitor performance metrics of docker containers using the cadvisor docker container.
For instructions click [here](https://github.com/insightfinder/InsightAgent/wiki/Cadvisor)

## Daemonset
Daemonset agent is used to deploy insightfinder agent as kubernetes daemonset to monitor performance  metrics of docker containers. For instructions click [here](https://github.com/insightfinder/InsightAgent/wiki/Daemonset)

## File Replay
InsightAgent supports replay mode in which the data from the csv file is read and sent to insightfinder server.

## Instructions to register a project in Insightfinder.com
* Go to the link https://insightfinder.com/
* Sign in with the user credentials or sign up for a new account.
* Go to Settings and Register for a project under "Insight Agent" tab.
* Give a project name, select appropriate Project Type. Click Register.
* Note down license key which is available in "User Account Information". To go to "User Account Information", click the userid on the top right corner.
