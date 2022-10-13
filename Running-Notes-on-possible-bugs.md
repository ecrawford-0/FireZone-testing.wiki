## Introduction

Below is a running list of possible bugs or issues I run into during testing firezone.  

### Functionality 

### Security

9/8/22 - I noticed when deploying firezone, when navigating using the go forward and go back page buttons. If I clicked back to the sign in page I could bypass entering my password again. Below is a gif of the behaviour explained above 

![2022-09-08 14-46-12](https://user-images.githubusercontent.com/61421800/189202855-f0e4535b-495c-47df-add3-917df2143c8a.gif)


10/13/22 - Noticed that unprivileged users could try add a new device by entering /new into the url. It will deny them when they try to submit the form, but should the check to see if they should be even able to access the page come before they send it? Below is the gif of the behavior

![unpriv account - Made with Clipchamp](https://user-images.githubusercontent.com/61421800/195679073-fc1e0c53-70e6-4ff3-8bd6-2a171fe27353.gif)

 