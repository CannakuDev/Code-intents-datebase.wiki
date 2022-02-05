Welcome to my coding tutorial for python! We will learn in this guide:

> 1. 1. * How to write a intents script! 



Basics:


What a Intents script is, is lines of code the read what "Discord.user" sends into "chat" in this case,

Example:

> 1. 1. * "intents": [
> 2. 2. *  {"tag": "greetings",
> 3. 3. *  "patterns": ["Hi"],
> 4. 4. *  "responses": ["Hello!"]},



patterns is what a user may or will say, Greetings the bot in this case:
you would say "hi", the bot will then see it is a greeting in side of "greetings",
and then will look at "responses", in this case for our response we have: "Hello!".
The bot will then take our "Hello!" and reply to the user with that,

REMEMBER:
THIS IS ONLY THE BASICS OF THIS SYSTEM!!!

Now if we wanted to add more then just one way of greeting our bot just do the following:

> 1. 1. * "intents": [
> 2. 2. * {"tag": "greetings",
> 3. 3. *  "patterns": ["Hi", "Hello!"],
> 4. 4. *  "responses": ["Hello!", "Hi"]},

This is a very simple way of righting code, ofc you can add as many "patterns" or "responses" as you want,
Now lets go ahead and add more intents not just "greetings",

> 1. 1. * "intents": [
> 2. 2. * {"tag": "greetings",
> 3. 3. *  "patterns": ["Hi", "Hello!"],
> 4. 4. *  "responses": ["Hello!", "Hi"]},
> 5. 5. *  {"tag": "age",
> 6. 6. *  "patterns": ["How old are you?"],
> 7. 7. * "responses": ["I am about a week old"]},

As you can see we added "age",
You can do this with anything down to "names", "swearing", heck even the newest p--n website! (Take a joke bitch)
You can always add more.

Well thats it for the basics! i hope you learned something cool! Have a great day!