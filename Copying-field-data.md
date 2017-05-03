# MongoDB
Just do a `mongodump` and you'll have all the `qbank` data! Depending on your configuration, it will most likely be stored in the following databases

- assessment
- assessment_authoring
- hierarchy
- id
- logging
- relationship
- repository
- resource

# Filesystem storage
The JSON data files will be located in the `webapps/` directory under the `qbank` installation (the path can be found by visiting `https://localhost:8080/datastore_path`). You'll want to copy the entire `webapps/CLIx/` directory (will include the student-uploaded files).

# Student-uploaded files
In either of the two above situations, you still need to copy the student-uploaded files, which are not stored in GridFS, but instead are stored on the filesystem. These files will be located in the `webapps/` directory under the `qbank` installation (the path can be found by visiting `https://localhost:8080/datastore_path`). You'll want to copy the entire `webapps/CLIx/studentResponseFiles/` directory.