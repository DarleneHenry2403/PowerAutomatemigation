# Power Automate Migration

Use this repository to keep Power Automate solution exports and document how to move them between Power Platform environments.

## Add a solution

1. Export the solution from the source Power Platform environment and add the export to this repository.
2. Record the required connectors, connection references, and environment variables. Keep credential values in Power Platform or your secret store.
3. Import the solution into a test environment. Map the connection references, set the target environment variable values, and run each flow with representative test data.

This repository starts with documentation. Local setup will depend on the solution and tooling added to it.
