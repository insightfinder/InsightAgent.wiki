# InsightAgent

InsightFinder agents can be used to monitor system performance on bare-metal machines, virtual machines and for docker containers.

The following types of agents are available:

    proc
    docker_remote_api
    cgroup
    cadvisor
    daemonset

## Proc
Proc agent is used to monitor system performance metrics on bare metal machines or virtual machines.

## Docker remote api
Docker remote api agent is used to monitor performance metrics of docker containers using docker remote api.

## Cgroup
Cgroup agent is used to monitor performance metrics of docker containers using cgroups.

## Cadvisor
Cadvisor agent is used to monitor performance metrics of docker containers using the cadvisor docker container.

## Daemonset
Daemonset agent is used to deploy insightfinder agent as kubernetes daemonset to monitor performance  metrics of docker containers.