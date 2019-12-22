**GHub** provides the following commands:
* [`reauthorize`](#REAUTHORIZE)
* [`cd`](#CD)
* [`ls`](#LS)
* [`cat`](#CAT)
* [`clone`](#CLONE)
* [`star`](#STAR)
* [`unstar`](#UNSTAR)
* [`watch`](#WATCH)
* [`unwatch`](#UNWATCH)
* [`fork`](#FORK) *This command is available only if installed from source*
* [`clear`](#CLEAR)
* [`exit`](#EXIT)
* [`help`](#HELP)

## REAUTHORIZE
The `reauthorize` command performs the OAuth procedure again.

## CD
The `cd` command is used to navigate through GitHub. Its usage depends on the current [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).

|Context|Usage|Action|
|---|---|---|
|root|`cd <user_tab>`|Go to a user's tab (ex: repos, stars, followers, following)|
|user|`cd <user_tab>`|Go to a user's tab (ex: repos, stars, followers, following)|
|repos|`cd <repo_name>`|Go to a repository|
|repo|`cd issues`|Go to the issues tab of the repo|
|repo|`cd pull_requests`|Go to the pull requests tab of the repo|
|repo|`cd <dir_name>`|Go to a directory in a repository|
|stars|`cd <repo_name>`|Go to a repository|
|followers|`cd <username>`|Go to a user's profile who is following the current user|
|following|`cd <username>`|Go to a user's profile who is followed by the current user|
|**any context**|`cd user <username>`|Go to any user's profile|
|**any context**|`cd repo <username>`|Go to any repository|
|**any context**|`cd org <username>`|Go to any organization. *Available only is installed from source*|
|**any context**|`cd ..`|Go to the precious location|
|**any context**|`cd`|Go to the profile of the logged-in user|

A new user tab is available if installed from source (will be added to the `pip` copy soon) called notifications. This is available only for the root user. It changes the context to `notifications.

## LS
The `ls` command is used to list all the items in the current location.<br>
*If used in the newly added `notifications` context, it will list all the unread notifications.*

## CAT
The `cat` command can be used only in the `repo`, `issue`, `pull_request` [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).<br>

|Context|Usage|Action|
|---|---|---|
|`repo`|`cat <filename>`|Show the contents of the file|
|`issue`|`cat`|Show info on the issue|
|`issue`|`cat comment`|Show the comments in the issue|
|`issue`|`cat events`|Show the events in the issue|
|`pull_request`|`cat`|Show info on the pull request|
|`pull_request`|`cat comments`|Show the comments in the pull request|
|`pull_request`|`cat commits`|Show the commits in the pull request|
|`pull_request`|`cat events`|Show the events in the pull request|


## CLONE
This command is used to clone a repo. Its usage depends on the [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).<br>
In **any context** it can be used as `clone <repo_fullname> <clone_dir>` (ex: `clone BBloggsbott/ghub ~/gitClones`). This will clone the repo to the `clone_dir`.<br>
In the `repo` [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context), it can also be used as `clone <clone_dir>` it will clone the current repo to the `clone_dir`.

## STAR
The command is used to star a repo. Its usage depends on the [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).<br>
In **any context** it can be used as `star <repo_fullname>` (ex: `star BBloggsbott/ghub`).<br>
In the `repo` [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context), it can also be used as `star` it will star the current repo.

## UNSTAR
The command is used to unstar a repo. Its usage depends on the [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).<br>
In **any context** it can be used as `unstar <repo_fullname>` (ex: `unstar BBloggsbott/ghub`).<br>
In the `repo` [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context), it can also be used as `unstar` it will unstar the current repo.

## WATCH
The command is used to watch a repo. Its usage depends on the [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).<br>
In **any context** it can be used as `watch <repo_fullname>` (ex: `watch BBloggsbott/ghub`).<br>
In the `repo` [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context), it can also be used as `watch` it will watch the current repo.

## UNWATCH
The command is used to unwatch a repo. Its usage depends on the [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).<br>
In **any context** it can be used as `unwatch <repo_fullname>` (ex: `unwatch BBloggsbott/ghub`).<br>
In the `repo` [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context), it can also be used as `unwatch` it will unwatch the current repo.

## FORK
*This command is available only if installed from source*<br>
The command is used to fork a repo. Its usage depends on the [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context).<br>
In **any context** it can be used as `fork <repo_fullname>` (ex: `fork BBloggsbott/ghub`).<br>
In the `repo` [context](https://github.com/BBloggsbott/ghub/wiki/The-Interface#Context), it can also be used as `fork` it will unwatch the current repo.

## CLEAR
This command is used to clear the GHub's screen. Similar to `clear` in Linux and `cls` in Windows.

## EXIT
This command is used to Quit GHub.

## HELP
In **any context** it can be used to show GHub's help. Also, all the commands have a help built into them. The command's help can be seen by passing `help` as an argument to the command (`<command> help`). Example: `ls help`