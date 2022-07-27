For more information as well as instructions to create new functions, look through the rest of the wiki. 

## Searching

*terminalSP* comes built in with a number of search commands. Use the following commands to search: 

- `google <search terms>`
- `reddit <subreddit>`
- `youtube <search terms>`
- `spotify <search terms>`
- `googlemaps <search terms>`
- `twitch <search terms>`

## Creating Bookmarks

Bookmarks are created with the `make <name> <link>` command. 

1. First, navigate to the directory that will contain the new bookmark with `cd`, or create a new directory with `mkdir`. 
2. Then, use `make <name> <link>` to create the new bookmark. 
3. Use `ls` to ensure the new bookmark has been added to the current directory. 
4. Type `go <name>` to open the bookmark’s link in a new tab. 

If you forget what your bookmark links to, use `inspect <name>` to output the bookmark’s link and the date & time that it was created in the terminal. Use `rm <name>` to delete a bookmark.

## Managing Directories

The following commands can be used to manage directories: 

- `cd <input>` - change directories.
    - `cd` returns to root (`/`) directory.
    - `cd /default/example/example/` navigates to the `/default/example/example/` directory from `/`.
    - `cd <child>` navigates to a child directory of the current directory.
- `ls` - list what’s in the current directory
- `pwd` - present working directory
- `mkdir <input>` - create a new directory. The new directory will be a child of the current directory.
- `rmdir <input>` - remove a directory, but doesn’t delete the bookmarks that were inside of it. Can only remove directories that are a child of the current directory.
- `mkpassword <password>` - set a password for private directories. This command only works if already in a private directory.
