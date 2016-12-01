_**Useless code:**_
 We have used an open source css project called minimum. The `style.css` comes from this project. Since we didn't know what kind of functionalities we are going to implement, we did not change the file. This css is a library, and we did not manipulate a valid library.

About comments on HTML page, it was a valid point. We have reviewed the pages and we tried to remove the few ones which were there.
About Inline script: We have tried to remove the inline js scripts as much as possible. There is only one case related to the Calendar, where the script must interact with thymeleaf, in this case removing the script leads to unclarity of code.

The UI works correctly in IE 11+,Firefox 49+,and Chrome 53+. But in in chrome in case the user saves username and password in the browser, the chrome sets these values in the input fields and it leads to the problem they mentioned.