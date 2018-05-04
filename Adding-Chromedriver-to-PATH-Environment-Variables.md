***
# Mac/OSX Instructions
***
Download Chromedriver and put it in a folder

1. Create a .bash_profile file <br>
`nano ~/.bash_profile`<br>
<br>
2. Add the chromedriver folder to the path. Type the following line in the .bash_profile file:<br>
export PATH="PATH_TO_YOUR_CHROME_DRIVER:$PATH"<br>
<br>
3. Run the following command to reload the .bash_profile file:<br>
`source ~/.bash_profile`<br>
<br>
4. Test the command<br>
`chromedriver`<br>
