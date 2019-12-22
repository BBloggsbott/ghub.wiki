The GHub prompt  will be in the following format:
```
ghub:<context> <location>>
```
where `context` is the current [context](#Context) and `location` is the current location in GitHub.

Example:
```
ghub:repo BBloggsbott/ghub>
```

## Context
The context specifies the type of the current `location`. It also determines the functionality of some [commands](https://github.com/BBloggsbott/ghub/wiki/Commands).<br>
GHub has the following contexts:
* `root` - the current location is in the profile of the user who is logged into GHub.
* `user` - the current location is in a user's profile.
* `stars` - the current location is in a user's stars tab
* `repos` - the current location is in a user's repositories tab
* `followers` - the current location is in a user's followers tab
* `following` - the current location is in a user's following tab
* `repo` - the current location is inside a repository
* `notifications` - the current location is inside the root user's notifications page
* `issues` - the current location is inside a repository's issues tab
* `pull_requests` - the current location is inside a repository's pull requests tab
* `issue` - the current location is inside an issue
* `pull_request` - the current location is inside a pull request