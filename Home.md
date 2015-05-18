# Welcome to the CSUMBCapstones Wiki!

### 1) Pivotal Tracker: 
    https://www.pivotaltracker.com/n/projects/1283272

### 2) Adding to Github:  
  ![Imgur](http://i.imgur.com/I1GII4u.png)

### 4) Activity UML Diagram:

![Imgur](http://i.imgur.com/SMK3DFC.png)

### User Diagram: 

![Imgur](http://i.imgur.com/hL3CWOq.png)

### Class Digram:

![Imgur](http://i.imgur.com/ccGMb0u.png?1)

### 5) Balsamiq mockup
![Imgur](http://i.imgur.com/Atj5H4c.png)
![Imgur](http://i.imgur.com/m35dcoo.png)

##8) Continuous Integration
![Image](http://blog.biicode.com/wp-content/uploads/sites/2/2014/11/logotravis.png)
For continous integration we used TravisCI for Continuous Integration. We had a lot of difficulties at first setting it up with phpunit - an industry-standard php testing framework. After some tinkering, it finally clinked to us what Travis was actually doing. Every time someone would request a pull, or the master codebase would be updated, Travis would launch up a barebones, virgin Linux machine to test the build against. We learned that Travis crawled through the .travis file to install the machine with certain dependencies like Composer or Bower before it actually ran the build. Through this, we were able to set up CI.

### 9) Vision Document:
To access the full document [click here](https://docs.google.com/document/d/1dPnVla7v8CjkhN4GcO9s2GiMIqt3bOF9rAjKSevIWLo/edit?usp=sharing)

### 10) 
   For the database as a service, several databases were researched including clearDB, firebase and mongolDB. ClearDB and firebase are more user friendly than mongolDB, also, clearDB has heroic integration. 

### 11) 
   Research on Cloud PaaS, IaaS and other platforms where your team is going to host your application and deploy your HelloWorld APP.

   I initially began with Heroku as recommended. The Hello World application can be found [here](https://peaceful-badlands-6518.herokuapp.com/). It was fairly simple to use and offers a good amount of plugins.