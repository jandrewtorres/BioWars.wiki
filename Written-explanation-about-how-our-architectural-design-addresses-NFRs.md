# How did we address our NFRs?

## The game engine shall send game updates to clients on a 1 second interval, to keep the user’s updated with current information.

By being a browser based game, any device that supports a browser will be able to access BioWars. This covers a wide range of devices (tablets, phones, computers).

The challenge here is supporting the different screen sizes. For computers and tablets, the web UI (shown in storyboard) works well. Mobile, on the other hand, is a different story. We will need to have a m.biowars.com (mobile domain), or make our web UI fully responsive through css magic. The former is probably our easiest option, and the route we take during implementation. Making the fully responsive UI will be very time intensive and make the css overly complicated. Seperating these concerns keeps things simple.

## The game shall be played on a web UI so that it can be played on any device with a browser, making it cross-platform and easily accessible (since there is no installation process).

By being a browser based game, any device that supports a browser will be able to access BioWars. This covers a wide range of devices (tablets, phones, computers).

The challenge here is supporting the different screen sizes. For computers and tablets, the web UI (shown in storyboard) works well. Mobile, on the other hand, is a different story. We will need to have a m.biowars.com (mobile domain), or make our web UI fully responsive through css magic. The former is probably our easiest option, and the route we take during implementation. Making the fully responsive UI will be very time intensive and make the css overly complicated. Seperating these concerns keeps things simple.

## User passwords shall be encrypted when saved into the database, to protect sensitive user information.

Users do not want their passwords to be hacked! Security of sensitive information is crucial.
We will be using an npm package called crypto that encrypts passwords before storing in our user database.

## The server shall support no more than 100 matches on a single server instance, and block creation of new matches on that server until more room opens up on the server, to avoid server lag and crashes.

It is important for BioWars to be accessible to all those who want to play, when they want to play. It is also important that the server does not crash, and the players do not experience lag. To address this, we are limiting the number of matches that can be played concurrently to 100. 

Why? Well, you can only call setInterval() so many times before you schedule too many callback methods. setInterval() actually puts the calls to the callback methods into an event queue, meaning the methods do not run concurrently. Therefore, if too many callbacks are being scheduled, users will experience lag, since the callbacks are not actually being executed on their scheduled interval.

This presents a scalability problem. Say our game does blow up and we have to support more matches. We would have to scale using a load balancer, docker containers, and contact our cloud hosting provider to allow us to run more server instances to be able to support the # of matches. We don’t imagine this will happen during csc 309. Until then, we will set a hard limit of 100 matches.


## Requests to the gameplay api must be authenticated to avoid hacking and cheating.

To be reliable and secure, the game cannot be easily hacked. For example, say anyone could send a request to: https://biowars.com/match/<match_id>/…. . Depending on our api, somebody could potentially alter the state of the game.

By making sure the routes have authentication tokens in the body of the request, we can ensure that only players within that match will be able to make such requests.

## Deliverables will be deployed on a dependable cloud hosting service, such as AWS or Heroku, to ensure 24/7 accessibility on the web.

AWS Elastic and Heroku make it extremely easy to deploy nodejs applications, and thusfar they have proven themselves to be reliable cloud based hosting services.

This also makes development easier. Using AWS Elastic or Heroku, continuous integration is as easy as git push heroku master. Add Travis CI in the mix and we have a slick development and deployment environment to allow for max productivity.



