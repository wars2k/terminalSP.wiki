
## Overview

Directories and Bookmarks are stored in localstorage. 

Each bookmark has a local storage instance that follows this format: 

```jsx
localStorage.setItem(<name>,<link>);
```

Each directory has a local storage instance that follows this format: 

```jsx
localStorage.setItem(<path>,<contents>);
```

The directory system relies on the `path` variable. When the terminal is first opened or refreshed, `path` is defined: 

```jsx
var path = "/"
```

This sets the path as the root directory, and this path is only changed when `cd` is used. 

## Making new directories

[[https://github.com/wars2k/terminalSP/blob/main/examples/mkdirExample.JPG|alt=mkdirExample]]

When a new directory is made with `mkdir <name>`, a new localStorage instance is created: 

```jsx
//args = the name of the new directory
args2 = args.replace(" ","");
args3 = args2.toUpperCase();
//establishes the path that the new directory will have
dirPath = path + args2 + "/";
localStorage.setItem(dirPath, args3);
```

When a new directory is made in localStorage, its value is set as its own name in all caps. This serves as a sort of title when using `ls` in the newly created directory. 

Additionally, another localStorage instance is set to hold the date and time that this directory was created: 

```jsx
var date = new Date();
var hour = date.getHours();
var min = date.getMinutes();
var month = date.getMonth() + 1;
var dateDay = date.getDate();
var year = date.getFullYear();
localStorage.setItem(dirPath + ".date", month + "/" + dateDay + "/" + year + " " + hour + ":" + min);
```

This localStorage gets its name by adding `.date` to the normal directory's name. This information is accessible with the `info` command.

Next, the newly created directory needs to be added to the contents of its parent’s localStorage instance. If it’s not in its parent’s localStorage, then this newly created directory won’t be accessible with `cd`. 

```jsx
//gets the contents of the parent's localStorage
window.existing = localStorage.getItem(path); 
//adds the name of the new directory to the contents of the parent directory
window.data = existing ? existing + "<br><span class='directory'>" + args2 + "</span>" : args2;
localStorage.setItem (path, data); 										 
line.innerText = args2 + " directory created.";
```

After this has finished, a new directory exists, and it has been added to the content of its parent’s localstorage. Additionally, the directory has a content of its own name in all caps. 

## Changing Directories

[[https://github.com/wars2k/terminalSP/blob/main/examples/cdExample.JPG|alt=cdExample]]

Changing directories is accomplished with the `cd <args>` command. 

First, the function checks if `args` is calling a private directory. For detailed info on this part of the function, see the Private Directories page.

Next, a series of `else if` statements determines what directory to change to. 

1. If `args2` is blank, then the function moves back to the root directory.
    
    ```jsx
    else if (args2 =="") {
    		path = "/";
    ```
2. If `args` is equal to "../", then we move backwards one directory: 

   ```jsx
   else if (args2 =="../") { //this command is used to move back a directory. 
		var newPath = path.slice(0, -1); //removes first instance of "/"
		var newPath2 = newPath.substring(1); //removes last instance of "/"
		var newPath3 = newPath2.substring(0, newPath2.lastIndexOf("/") + 1); //splits at last instance of "/"
		path = "/" + newPath3;
   ```

3. If `args2` includes “/” and we are in the “/” directory, then we can navigate directly to any directory. 
    
    ```jsx
    else if (args2.includes("/") && path == "/" && localStorage.getItem(args2) != null ) {
    		path = args2;
    ```
    
    For example, with this statement it is possible to navigate from `/` directly to `/default/testdirectory/testsdirectory2` .
    
4. This statement is used for navigating between parent and child directories. It checks to make sure that the destination child directory is included in the parent directory’s localStorage.
    
    ```jsx
    else if (localStorage.getItem(path).includes(args2)) {
    		path = path + args2 + "/";
    ```
    
5. The final `else` statement is used for errors. It simply returns to the root directory and outputs an error. 

## Listing the contents of a directory

The `ls` command outputs the sub-directories and bookmarks located within the current directory. 

```jsx
function ls() {
	var line = document.createElement("div");
	createEntry();
	document.getElementById("terminalContent").prepend(line);
	line.innerHTML = localStorage.getItem(path);
}
```

To do this, the function simply outputs the localStorage of the current path. 

## Removing a Directory

The `rmdir <args>` command is used to remove directories. 

First, the function checks to see if the user is trying to delete the **default** directory.

```jsx
if(shortArgs == "default") {
		line.innerHTML = "<span class='warning'>cannot delete default directory.</span>";
	}
```

This causes issues with the localStorage of `/` since it ensures that it has some sort of content, so this statement prevents the **default** directory from being removed.

Next, the function checks to make sure that the directory that is being removed actually exists inside the current path’s localStorage.

```jsx
//checks to see if the directory actually exists
else if(localStorage.getItem(path).includes(shortArgs)) {
	//if it exists, delete its localStorage
	localStorage.removeItem(path + shortArgs + "/");
	line.innerText = "directory " + args + " removed.";
	//now, remove the directory's name from the parent directory's localStorage
	existing = localStorage.getItem(path);
	substring1 = args.replace(" ","");
	substring = "<br><span class='directory'>" + substring1 + "</span>";
	localStorage.setItem(path, existing.replace(substring,""));
```

Finally, if the requested directory does not exist, then the terminal outputs an error.

## Getting directory info

When a new directory is created with `mkdir`, a localStorage instance named `<directory_name>.date` is created with the current date and time as its content. 

To access this information, use the `info` command inside a directory. 

```jsx
function info() {
	var line = document.createElement("div");
	createEntry();
	document.getElementById("terminalContent").prepend(line);
	if (localStorage.getItem(path + ".date") == null)
	{
		line.innerHTML = "<span class='warning'>ERROR: no info found for " + path;
	} else {
		line.innerText = localStorage.getItem(path + ".date");
	}
}
```

The function checks to see if date information for the current directory exists. If it doesn't, the terminal outputs an error. 

If it does, `localStorage.getItem(<directory_name>.date)` is put on a new line in the terminal. 
