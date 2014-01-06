The web interface allows to read, edit, add and delete Datasets, Samples, Madweight configurations and runs. It is nevertheless advised to use the python scripts when possible instead.

The main purpose of the web interface should be for read-only access.

Only the adminUser user is created by default. It is suggested to add the following users:
1. readOnlyUser (role "READ ONLY")
1. user (role "EDIT")
1. powerUser (role "DELETE")