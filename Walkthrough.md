# Setup
* Go to [Node JS](https://nodejs.org/en/) website and follow the instructions there to install node. Install Create React Native App using this command: `npm install -g create-react-native-app`. Initialize your App using this command: `create-react-native-app quote-generator`.

* Install [Expo](https://expo.io/) on your phone and your computer. Navigate to your project folder using this command: `cd quote-generator`. Start your app with this command: `yarnpkg start`. Open expo in your phone. Scan the QR code.

# Rendering the quote and author
* Inside your `quote-generator/App.js` file, add this list of [quotes](https://gist.github.com/rrjoson/183946fd2ef2bc7705d32d0d5fd35150). Replace the contents of the View component with this [code](https://gist.github.com/rrjoson/2b71423e0870429993057888df97dc2a). Afterward, add this [code](https://gist.github.com/rrjoson/2c5af242671e1f52329d39754f86e2a5) inside the styles.container object to center the text. 

* Inside the styles object, add your styling for the message and author text using this [code](https://gist.github.com/rrjoson/a557b9b171cad3de5d72d0b3fca04b33). Now that you have finished setting up your styling for the message and author text, replace this [code](https://gist.github.com/rrjoson/1a12ba747d1fa2d047c8adc1726e5273) with this [one](https://gist.github.com/rrjoson/5704fe49f977edec9634ff170844c445).

# Adding the button
* Now for you to be able to add a button, we need to import it first. Replace this [code](https://gist.github.com/rrjoson/ce2efc61111840bddd73ff6b75e5f5e4) with [this](https://gist.github.com/rrjoson/59042764532f8a41025ecfb6c4eacd0d). After importing it, you can now add this [snippet](https://gist.github.com/rrjoson/5253832fac2df663158d7034e20389c4) below this [code](https://gist.github.com/rrjoson/01c0ebf61b8c98848f8ace08e43af348) to add the button. After that, add some styling to your button by following this [revision](https://gist.github.com/rrjoson/4d37c2e1d24af1185c01dadc1b812cba/revisions). Lastly, for our styling to take effect, follow this [revision](https://gist.github.com/rrjoson/da3de7b66dd9ea711596384499420279/revisions).

* For us to actually make our app work, update your button component with this [revision](https://gist.github.com/rrjoson/2639ce2d03889e4c3e63dbe9668d2ccf/revisions). Now let's add our function using this [code](https://gist.github.com/). Lastly, add your state with this [snippet](https://gist.github.com/rrjoson/697450ff672d6ab43c1abe2d5a9dafc1).

# Dynamic quotes
* Replace your render method with this [code](https://gist.github.com/rrjoson/5594100424452c1203e1ebcd14b62fb7). Now tapping the button should changem the currenlty shown quote.

# Custom fonts

* Import font using this: `import { Font } from 'expo';`. Add this to your state: `isFontLoaded: false,`. Load the font on mount [CODE](https://gist.github.com/rrjoson/1bc1da346d5d8c9b81b2607ffadae211)

* Setup in render using this code: `const { isFontLoaded } = this.state;`. Add fonts to styling. [CODE](https://gist.github.com/rrjoson/abff481e6bcc793d86986a536dd57da5)

