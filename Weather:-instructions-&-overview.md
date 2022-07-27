*terminalSP* includes a weather command that outputs the current weather for a given location.

For example, typing “weather boston” outputs the current temperature, conditions, & wind speed for Boston, Massachusetts. 

[[https://github.com/wars2k/terminalSP/blob/main/examples/weatherExample.JPG|alt=weatherExample]]

## Instructions for using `weather`

Follow these steps to make the weather command function as expected. 

1. Sign up for a free API key on the [[OpenWeatherMap](https://openweathermap.org/price)](https://openweathermap.org/price) website. 
2. Create a new file in the root directory of *terminalSP* named `config.js`. 
3. In this file, create an array with the following information: 
    
    ```jsx
    var config = {
    	MY_KEY : //your key goes here
    }
    ```
    
4. Save this file, and be sure to include it in your `.gitignore` file to prevent accidentally publishing your API key on Github.

Now, `config.MY_KEY` will be called wherever the API key is needed. 