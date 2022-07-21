## Inputting Commands

After typing a word in the terminal input, hitting **enter** runs a function that checks to see if that input is a command. 

```jsx
input.onkeyup = function(e){
    if(e.keyCode == 13){
    	var input = document.getElementById("input");
    	var inputValue = input.value;
    	var command = inputValue.split(" ")[0];
    	var args = inputValue.replace(command, "");
    	window[command](args);
    }
   }
```

For example, typing “clear” in the terminal and hitting **enter** runs the `clear()` command. 

Additionally, each word that comes after the first word in the terminal input is used as arguments for the entered command. 

For example, typing “google how to use github” and hitting enter runs `google(args)` where `args = "how to use github"`. 

## Writing New Commands

Therefore, creating a new command is as easy as writing a new function. The following code is the `youtube` command. 

```jsx
yt = youtube
function youtube(args) {
	var line = document.createElement("div");
	createEntry();
	document.getElementById("terminalContent").prepend(line);
	line.innerText = "redirecting to youtube";
	var search = args.replace(" ", "+");
	window.open("https://www.youtube.com/results?search_query=" + search, '_blank').focus();
}
```

Almost all commands must have the first four lines of code: 

```jsx
	var line = document.createElement("div");
	createEntry();
	document.getElementById("terminalContent").prepend(line);
	line.innerText = "redirecting to youtube";
```

1. The first line creates a div in the terminal. This div holds the response that the terminal will echo back once the command is run. 
2. Line 2 runs the `createEntry()` function, which creates a div, makes its content repeat what was just entered into the terminal, and then attaches that div to the terminal content. 
3. Line 3 simply attaches the div that was created in line 1 to the terminal. 
4. Line 4 gives that same div its content. In the case of the `youtube` command, that content tells the user that the terminal is redirecting to youtube. 

The rest of the code depends on the function of the command that is being created.