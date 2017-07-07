Regardless of if you run `qbank` with MongoDB or the filesystem, you may need to transfer data from one server to another. 

# Migrating MongoDB data to filespace
This is necessary when running `unplatform`. You can use a script like [this in this gist](https://gist.github.com/cjshawMIT/07b646ee168584480ac92538e22f13a7) to get the data from MongoDB to `json` documents.

# Migrating filespace data to MongoDB
If you have a system with `json` documents in filespace and want to transition to MongoDB backed persistence, you can use a script like [this this gist](https://gist.github.com/cjshawMIT/1a9516bec04b98997e35f93cdbff44a0).

# Media files
These are always stored in `webapps/CLIx/datastore/repository/AssetContent/` whether you are using MongoDB or filespace, and always need to be copied over when doing a data migration / export.