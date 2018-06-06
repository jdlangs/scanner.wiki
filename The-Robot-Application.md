# References

The [roscpp overview page](http://wiki.ros.org/roscpp/Overview) will be very useful as a reference for:
  - [Publishers/Subscribers](http://wiki.ros.org/roscpp/Overview/Publishers%20and%20Subscribers)
  - [Services](http://wiki.ros.org/roscpp/Overview/Services)
  - [Parameters](http://wiki.ros.org/roscpp/Overview/Parameter%20Server)

# Setup scanner node

- Clone the `scanner` repo to your workspace
  - `https://github.com/jdlangs/scanner.git`

- Define a service type inside the scanner package to acquire a point cloud scan
  - Empty request
  - Response should just have a bool success value (the actual point cloud will be published on a topic)

# Modify perception node
  - Subscribe to topic published by scanner
  - Modify filters
    - Remove plane segmentation step
    - Debug this by calling the get_scan service manually through RQt and observing the filtered cloud in rviz
  - Compute the pick location (centroid of the filtered cloud)
    - Use pcl's [compute3DCentroid](http://docs.pointclouds.org/1.8.1/group__common.html#ga26f5d53ac5362b04a5c8ed68c4c39038) function
  - Create a Pose publisher type and publish the pick location

# Modify the Scan-And-Plan node
  - Add a service proxy to call the scanner
  - Add a loop to do the entire scan and plan process 5 times
  - At the beginning call the get_scan service and check that the response is set to `true`
  - Add a `waitForMessage` call for the topic that the perception node publishes
  - Set the pose message as a pose target for the move_group