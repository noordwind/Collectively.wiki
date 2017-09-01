![Collectively](https://github.com/noordwind/Collectively/blob/master/assets/collectively_logo.png)

**Let's go for the better, Collectively.**
----------------

**Collectively** is an open platform to enhance communication between counties and its residents. It's made as a fully open source & cross-platform solution by [Noordwind](https://noordwind.com).

Find out more at [becollective.ly](http://becollective.ly)

**The idea**
----------------

It all began in September 2016, when we decided that it'd be nice if we could somehow report e.g. the litter left in the woods using some designed application for this purpose. Thus, we started working on our own solution, and since we're the strong believers of the open source software, which provides the transparency required to gain the real trust of the users, we also decided that everything will be created this way.

Everything we did was by using our own funds and free time, as we did not look for the investors, as the typical startup business. Since the local communities and citizens lacked such tool, we thought that someone should change it and deliver a platform that'd help us to improve the environment. We believed, and still, do believe, that it's high time that citizens, including me, you or your neighbors will take care of their city as well, instead of just relying on some public services or companies. You can think of it as one step towards the so-called Society 2.0. 

**The evolution**
----------------

After some time, we realized that our solution doesn't have to be tied only to negative things such as litter, so it can be much more open and universal tool, that will allow sending remarks (as we named it such) about positive things as well. Eventually, we chose 4 categories: defects, issues, suggestions, praises - which means that you can report something that you don't like, as well as something that you find to be nice and enjoyable.

**The current**
----------------

After few months of work, we started talking to some municipalities in Kraków (which is where the idea was born) and finally gained some attention. We're very happy to state that our first official partner is [ZZM](http://zzm.krakow.pl) (Zarząd Zieleni Miejskiej) - the unit responsible for taking care of green areas, trees, parks etc. With their support and belief in the Collectively platform, we strongly believe that it will be the first, very important step into changing the mentality of the citizens, by giving them such tool, that is easy to use, fully open and transparent and provides the link between public services and citizens, so that each one of us can take care of the environment that we are surrounded by and has a direct impact on our lives.

**The future**
----------------

There are a lot of different scenarios that would further enhance the usage of the platform, just to name a few:
* Partnership with more public services or companies in order to work with them together on relevant tasks.
* Introduce gamification features to get the people more involved in resolving the sent remarks.
* Make use of the AI such as image recognition services in order to easier categorize the remarks and distribute them to the relevant groups.
* Add a new category for the micro jobs, so that people could ask for help and get paid for the resolved tasks.
* Implement the [Blockchain](https://www.blockchain.com) technology for the inner payments between the users (related to the micro jobs).
* Allow the users to organize and together perform some actions or raise the funds for the particular goals.
* Provide the identity (single account) that connects the citizens with the different public units.

**The possibilities**
----------------

The Collectively platform can be used for the variety of purposes, as it's pretty universal solution designed for reporting things (by sending remarks) that can be of any nature, which means that you can build your own tool on top of the Collectively that is suited to your custom needs. There are many features available out of the box, such as:
* User registration, verification and authentication using email or Facebook.
* Account management (notification settings, avatars, password, favorite remarks, locking).
* Remarks - sending, browsing and processing, including groups, description, tags, photos and different states.
* Optional groups and organizations with different member roles and criteria.
* Social features such as comments, activities, votes.
* Reporting rules violation by users.
* Statistics for the variety of entities.
* Customizable email notifications.
* Multi-language applications. 
* Responsive web applications.
* Native Android application (early beta).

**The tech**
----------------

You can find more info about the tech-stack by browsing the repositories related to the particular project but in general, this is what our architecture and stack look like:

* Distributed, cloud based, open source platform, built with microservices.
* Orchestration and [Docker](https://www.docker.com) container based services management using [Rancher](http://rancher.com).
* Core API and microservices are written mostly using C# and [.NET Core 2.0](https://www.microsoft.com/net/core).
* [RabbitMQ](https://www.rabbitmq.com) as service bus, [MongoDB](https://www.mongodb.com) as storage, [Redis](https://redis.io) for caching and [AWS S3](https://aws.amazon.com/s3) for files.
* [Travis CI](https://travis-ci.org/noordwind) for the CI & CD services.
* Logging with [ELK Stack](https://www.elastic.co/webinars/introduction-elk-stack) and [Serilog](https://serilog.net).
* [JWT](https://jwt.io) authentication for the end users and internally between services.
* Native [Android](https://play.google.com/apps/testing/com.noordwind.apps.collectively) application (early beta).
* Responsive [web application](https://app.becollective.ly) built with [Aurelia](http://aurelia.io) framework.
* Administration [panel](https://panel.becollective.ly) built with [React](https://facebook.github.io/react/) framework (work in progress).
* Real-time [communication](https://websockets.becollective.ly) using WebSockets with [Socket.IO](https://socket.io) framework.

**The links**
----------------

* [Landing page](http://becollective.ly)
* [Fanpage](https://www.facebook.com/becollectively)
* [Responsive web application](https://app.becollective.ly)
* [Android application (early beta)](https://play.google.com/apps/testing/com.noordwind.apps.collectively)
* [GitHub repositories](https://github.com/noordwind)
* [Feedback forum](http://forum.becollective.ly)
* [API documentation](http://docs.collectively.apiary.io)
* [Build services](https://travis-ci.org/noordwind)
* [Application guide (in Polish)](http://becollective.ly/guide-pl)
