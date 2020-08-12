Welcome to the s-config-server wiki!

**Some analysis and findings**
1. If there are multiple profiles, last one will override all profiles
1. No matter the order default profile will always be overridden, if there are any other profiles.
1. File are only searched in applicable profile.
1. > if profile is default, then file will only be searched in github
1. > if profile is native, then file will only be searched local classpath
1. > multiple git location and class paths in the same environment can be attached i.e. multiple GIT repo or branch can be pointed. 