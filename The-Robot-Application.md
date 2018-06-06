# Setup scanner node

- Clone the `scanner` repo to your workspace
  - `https://github.com/jdlangs/scanner.git`

- Define a service type inside the scanner package to acquire a point cloud scan
  - Empty request
  - Response should just have the point cloud

# Modify perception node
  - Subscribe to topic published by scanner
  - Modify filters
  - Compute the pick location (centroid of the filtered cloud)
  - Create a Pose publisher type and publish the pick location

# Modify the Scan-And-Plan node
  - Add a service proxy to call the scanner
  - Add a subscriber to 