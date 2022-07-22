Private directories are any directories that include the `privatekey` in their name. By default, the `privatekey` is `#`, so a directory named “#test” would be considered private. The `privatekey` can be changed on line 4 in the script. 

Private directories are password protected. The default password is “admin”, but the password can be changed with the `mkpassword <new password>` command when inside of a private directory. 

![privateExample.JPG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/df496183-7b8f-46d2-9e05-a6e35cd49d61/privateExample.jpg)

## Code Details

Checking for private directories occurs each time `cd` is used. 

This happens with two IF statement: 

```jsx
if (args2.includes(privatekey)) { 											
		if (localStorage.getItem(path).includes(args2)) {
```

First, the function checks to see if the argument of `cd` includes the private key. If it does, the function performs another check to see if the requested private directory actually exists. For more information on how directories are tracked, read [[this page](https://github.com/wars2k/terminalSP/wiki/How-the-directory-system-works)](https://github.com/wars2k/terminalSP/wiki/How-the-directory-system-works). 

If both statements are true, then the normal terminal input transitions into a password input: 

```jsx
line.innerText = "enter password";
var passwordInput = document.createElement("input"); 				
passwordInput.setAttribute("id", "passwordInput");
passwordInput.type = "password";
passwordInput.style.all = "unset";		
document.getElementById("input").style.display = "none"; 			
document.getElementById("terminal").append(passwordInput); 			
passwordInput.focus();
```

In the above code, the following occurs: 

1. a line in the terminal is created that says “enter password”
2. a new input div is created, and it is give the `passwordInput` ID and the `password` type. It’s default styles are also removed. 
3. The normal terminal input’s display is changed to `none`, and the new password input is appended to the terminal and focused. 

At this point, a new function is performed when the `enter` key is pressed: 

```jsx
passwordInputId.onkeyup = function(e){
if(e.keyCode == 13){
    var confirmPassword = localStorage.getItem("password");	       
    var password = document.getElementById("passwordInput").value; 
	  if (password == confirmPassword) {  						   
		       path = path + args2 + "/";
           passwordInputId.remove(); 								   
           document.getElementById("input").style.display = "inline"; 
           line.innerText = "correct password. entering " + path;
           document.getElementById("input").focus();
     }
     else{
           path = "/";
           passwordInputId.remove();
           document.getElementById("input").style.display = "inline";
           line.innerText = "incorrect password. returning to /";
           document.getElementById("input").focus();
      }
```

When the `enter` key is pressed, the value of the password input is stored in a variable called `password`. An if statement checks to see if `password` is equal to the actual password (which is received from localStorage.

If the passwords match, the following occurs:

1. The path is changed to represent the location of the private directory.
2. The password input div is removed. 
3. The original input is restored and focused. 
4. The terminal outputs a line informing the user that the correct password was used. 

If the passwords don’t match, the following occurs: 

1. The user returns to root with `path = "/"`. 
2. The password input div is removed.
3. The original input is restored and focused. 
4. The terminal outputs a line informing the user that an incorrect password was used.