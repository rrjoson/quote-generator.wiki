# Setup

1. Install [Node JS](https://nodejs.org/en/)

2. Install Create React Native App 
`npm install -g create-react-native-app`

3. Initialize your App
`create-react-native-app quote-generator`

4. Install [Expo](https://expo.io/) on your phone and your computer

5. Navigate to your project folder
`cd quote-generator`

6. Start your app
`yarnpkg start`

7. Open expo in your phone
 
8. Scan the QR code


# Rendering the quote and author
* Inside your `quote-generator/App.js` file, add this list of [quotes](https://gist.github.com/rrjoson/183946fd2ef2bc7705d32d0d5fd35150). Replace the contents of the View component with this [code](https://gist.github.com/rrjoson/2b71423e0870429993057888df97dc2a). Afterward, add this [code](https://gist.github.com/rrjoson/2c5af242671e1f52329d39754f86e2a5) inside the styles.container object to center the text. 

* Inside the styles object, add your styling for the message and author text using this [code](https://gist.github.com/rrjoson/a557b9b171cad3de5d72d0b3fca04b33). Now that you have finished setting up your styling for the message and author text, replace this [code](https://gist.github.com/rrjoson/1a12ba747d1fa2d047c8adc1726e5273) with this [one](https://gist.github.com/rrjoson/5704fe49f977edec9634ff170844c445).