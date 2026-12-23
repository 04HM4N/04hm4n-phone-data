# what does your phone give away?

my third project for hack club explorables.

the question is: what does your phone give away about you?

on the page you flip switches for things a phone does every day: wifi, location, cookies, a social media app, the advertising id, and three app permissions (contacts, microphone, photos).

every switch has its own gray box. the box says what a website or an app could learn from that switch, with a made up example.

below the switches there is a profile box. every switch that is on adds one sentence to it. with all eight on it looks like a short report about a person. thats the point: none of the single things looks that bad, but together they add up.

at the end there is a short list with things you can actually do.

## what i built it with

plain html, css and javascript. everything is in one `index.html`. no libraries, no framework, no build step, nothing to install.

## how to run it

open `index.html` in your browser. thats it.

if you want a local server instead:

    python3 -m http.server 8000

then open http://localhost:8000

## live version

https://manoah.hackclub.app/handy/

## source code

this repo. the live source folder is also at https://manoah.hackclub.app/handy/src/

## some notes

- the page does not read your phone, your location, your contacts or your photos. the checkboxes are the only input
- nothing is sent anywhere and nothing is saved
- all examples in the gray boxes and in the profile are made up. the sentences are fixed text in the code
- its a model, not a measurement. real phones track more or less than this depending on the model and the settings
- the cookies switch is a bit simplified. blocking third party cookies can also break some logins
- there are no images in the project

## how i used ai

i used freebuff, an ai coding assistant, to build this project. i had the idea, picked the eight switches and decided what the page should show. freebuff wrote the html, css and javascript and the first draft of the page text. i went through all of it, changed the parts i wanted different and tested the page myself. freebuff also helped me clean up this readme.

## credits

made by 04hm4n for hack club explorables. the idea came from the explorables tutorial on explorables.hackclub.com. the first project was about local encryption in the browser, the second one about guessing passwords. i did not copy code or images from anywhere.
