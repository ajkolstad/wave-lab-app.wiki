# Project Beginnings
Early on in the project, I came up with the whole system's architecture. The idea was to have a database at the core of the project and have each component - the client, valve opener, and depth sensor - all interact with the database individually. 

![System Overview](https://i.imgur.com/bD5DACF.png)

# Taking Shape
With the architecture done, I started out making the website and the database. I decided on MySQL because of past experience and got the schema nailed down pretty quickly. I wrote the web server in NodeJS, Express, and Express-Handlebars. I felt it was important to get the website done as quickly as possible to get design feedback from our project partner, so I worked hard to play with different designs and flesh out the website as much as I could. The nice thing about making the whole site yourself is that you don't need to trip over other developers' feet, but the downside is that it is a monumental task.

My first mockup of the site was very iOS inspired

![Original Design](https://i.imgur.com/4X7saww.png)

But I eventually moved over to BootstrapJS for the frontend and brought the design to where it is today

![Current Site](https://i.imgur.com/BAb9LAY.png)

The move over to BootstrapJS was a really good move and helped clean up the html considerably. It also gave us built in support for mobile browsers, and with the addition of already using Express-Handlebars, made for a very clean setup for the website.

# The Nitty Gritty

The hardest part with the website was having the Node server interface with out MySQL database. This was not something I had done before and it was holistically very difficult for me to learn and get up and running. While retrieving data from the server wasn't that bad, the worst part was user authentication to give admin control. This would grant the user access to setting new depth requests. It took me a very long time to get sign in working, and I eventually got the entire website fully featured, with the depth graph being set up later in development.

# Time

While I was quick to act on the website, webserver, and database, I wish I had more time for the mobile app. I was the only person in the group with a Mac, so I was the only one able to use XCode for our iOS app's development. I had never used XCode or Swift, the coding language used, before, but I was hopeful that I could learn it relatively quickly and get the app to a working state.

Unfortunately though, my coursework had increased dramatically in the following quarters so I had far less time to work on the app, and I was finding it hard to get a grasp of Swift. I had a design prototype done, that was a functioning interface, but without the database connection, but that is unfortunately where is still is. Hopefully someone can take the reigns on that project and get it working, but I unfortunately just didn't have enough time.

# Finally

All in all, I'm really proud of what I've accomplished. I learned a lot, made a lot, and ultimately created a fully working website, webserver, and database - the database being the core for ever other part of our project. My teammates helped me out a lot, and I hope I've been helpful to them as well, but this whole project was a great experience.