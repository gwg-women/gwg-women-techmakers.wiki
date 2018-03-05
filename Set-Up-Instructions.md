### Following these instructions will enable you to run the app locally with your own Google Maps API key.
This is an essential first step to contributing to this project.

#

[Special instructions for beginners](http://dont-be-afraid-to-commit.readthedocs.io/en/latest/git/commandlinegit.html) - Follow these steps up to "Give GitHub your public keys".

#

<details><summary>Cloud9 Set Up Instructions</summary><p>

1. **Visit [https://c9.io/account/ssh](https://c9.io/account/ssh) and copy the key below _"Connect to your private git repository"_.** (It's a very long string that starts with `ssh-rsa` and ends with your email.)	


2. **Paste your C9 ssh key into your GitHub account.** Go to [https://github.com/settings/keys](https://github.com/settings/keys) and click _"New SSH key"_. 


3. **Enter a title** (e.g.  'Cloud9'), paste the ssh key that you copied in the previous step, and click _"Add SSH key"_.


4. **Choose "Clone with SSH" _instead of_ "Clone with HTTPS"**. When you stage files with `git remote add origin`, you should use a link that looks like this: `*git@github.com:*YOUR_USER_NAME/YOUR_REPO_NAME.git`. Pay attention to how that differs from `*https://github.com/*YOUR_USER_NAME/YOUR_REPO_NAME.git`. While cloning with SSH creates a remote that uses ssh authentication, the latter uses https, so it'll always prompt you to enter your username and password to authenticate the connection.


5. Once you've completed these steps, continue to the general set up instructions.

</p></details>

#

<details><summary>General Set Up Instructions</summary><p>

1.  **Locate the** `package.json` **file and run command** `npm install` **from it's root directory to install all the dependencies.** 


2.  **Get a Google Maps API key:** 
    - Go to the Google API Console. [LINK](https://console.developers.google.com/apis)
    - Create or select a project. 
    - Click Continue to enable the Google Maps Android Backend API. `https://console.developers.google.com/flows/enableapi?apiid=maps_android_backend&reusekey=true` 
    - Enable the Google Maps JavaScript API
    - On the _"Credentials"_ page, get an API key. [Click here for more detailed instructions on getting an API key](https://developers.google.com/maps/documentation/android-api/signup)

3. **Get a OpenWeatherMap API key:**
    - Go to the [OpenWeatherMap how to start](https://openweathermap.org/appid) page and click sign up  
    - Create a free account
    - Go to the API Keys tab

4. Copy the .env.example file to create your own .env file.

5. Add your keys to the REACT_APP_GKEY and REACT_APP_WEATHERKEY strings in your .env file.

6. Install the dependencies. NPM: **npm install** or Yarn: **yarn install**

7. Type in **npm run build** or **yarn build** to prep the task.

8.  Run the app by typing in NPM: **npm start** or Yarn: **yarn start**. You should be able to see it run on localhost:3000.


</p></details>