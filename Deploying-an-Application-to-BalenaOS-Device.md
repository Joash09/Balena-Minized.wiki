BalenaOS was built with containerization in mind. As a result any application that you may want to run on a BalenaOS device will need to be packaged into a Docker container.

Note: A Docker container is automatically terminated when the code inside finishes. This often isn't ideal for our use cases as we'd like to see the results after executing. Therefore when packaging the container it is useful to have continually running code like an infinite loop. 

Docker images are defined using a Dockerfile which specifies the environment in which the code will run, any dependencies which need to be installed and any other instructions the user would like to execute inside the container. 

\\ TODO