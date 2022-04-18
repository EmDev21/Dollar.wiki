# Basics

In order to add commands, you will add a function in the commands.js file.

First let's analyze how a command is made :
```js
time = clock;
function clock(args) {
    var today = new Date();
    block_log(today.getHours() + ":" + today.getMinutes() + ":" + today.getSeconds());
}
```

As you can see, a command is just a function, the first line also show you how to add aliases.\
To print a string in the terminal, you can use the ```block_log(string)``` function.

# Arguments

A command function always take args as a parameter (string).\
Arguments are parameters used by the user to add context to their command.\
Here you can see how the ```google``` command uses arguments to get what the user wants to search.

```js
g = google;
function google(args) {
    if (args != undefined) {
        search = args.replace(" ", "+")
        window.open("https://www.google.com/search?q=" + search);
    } else {
        window.open("https://www.google.com");
    }
}
```



