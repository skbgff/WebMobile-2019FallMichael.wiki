### Introduction: 
This is our lab report for our first lab for the Web Programming part of this course. We worked in a group of three: Daniel Bae #3, Michael Bae #4, and Anthony Le #20. Daniel and Anthony worked on the API and creating functions together and Michael worked on setting up the components HTML and CSS. We all worked on the user authentication together. It was very challenging with a lot of technical difficulties, but we managed to get some of it working, but could not complete all of the features that we wanted to. We used Anguler CLI, MongoDB, Node.js, and Express.js for this lab.

### Objective: 
Create a student portal website like Canvas where students can create their own account and enroll in classes. The website should use MongoDB to store the users and authenticate logins for faculty and students. Faculty can do everything students can with addition to being able to create new classes. Students need to be able to enroll in classes create by faculty. Students will also have friends and a calendar that shows the schedule of their courses.

### Approaches, methods: 
Daniel and Anthony studied our past ICPs to do the API and make the functions. Michael wasn't able to work on the HTML and CSS too much because MongoDB stopped working on Michael and Daniel's laptops. At first we had the basic HTML and CSS with bootstrap just to output the information and get it running. Then MongoDB stopped but we tried adding some CSS and more bootstrap elements in order to make the website look better, but we couldn't test it. We looked up a tutorial online for the login authentication at https://codeburst.io/using-angular-route-guard-for-securing-routes-eabf5b86b4d1.

### Workflow: 
First we set up the basic HTML and CSS to get things showing up. Then we went to the link above and learned how login works and then made the login. At first we got the admin and user accounts separate, but we started getting an error for some reason after a few days so we got rid of the admin part and plan to reimplement it. After that we studied our last few ICPs with APIs and started to code the api.service page and then after that we implemented the functions into the different components where they were needed. We then created each component; first we created the homepage where it should show the classes if the student is logged in. Second we worked on the create-user-main component where users can register for a profile. Then we worked on the user-access component where users can login. After that we made the components to create courses and enroll students in the courses. Lastly we made the components to view all the classes and students. Once we got done with the components we started working on the bootstrap elements and CSS but couldn't test any of it because our MongoDB and npm run start stopped working. We are still trying to fix it so we can run the website and style it more so that it looks better.

### Parameters: 
We created all of the components, used npm install, npm run start, mongod, and mongo. We used Angular CLI and WebStorm to do all of this. 

![](https://github.com/skbgff/WebMobile-2019FallMichael/blob/master/2019Fall-Web/Group3Lab1/Documentation/Screen%20Shot%202019-11-03%20at%2011.17.48%20AM.png)
![](https://github.com/skbgff/WebMobile-2019FallMichael/blob/master/2019Fall-Web/Group3Lab1/Documentation/Screen%20Shot%202019-11-03%20at%2011.18.27%20AM.png)
![](https://github.com/skbgff/WebMobile-2019FallMichael/blob/master/2019Fall-Web/Group3Lab1/Documentation/Screen%20Shot%202019-11-03%20at%2011.18.39%20AM.png)

### Evaluation: 
This Lab was very difficult and we tried to do as much as we can, but we are all new to web development and couldn't figure out a lot of it. We are still going to try and finish everything on our free time, but for now this is all that we can submit. Once we get npm run start to work and MongoDB running again we should be able to fix it up and finish it pretty soon. It was challenging, but we are glad we got to try it.

### Conclusion: 
We learned a lot in this lab, but we were so inexperienced with MEAN Stack development that we couldn't implement every feature. If we had more time to work together and if our technical difficulties were solved quickly we could have finished everything on time. We are going to do our best to finish it still even though it's too late so that we can learn everything. We got the user login, sign up, class create, and view students/classes working. Also the link to the bookstore, but we couldn't get the calendar, friend system, or teacher's page working. We also haven't added authentication for the faculty yet.
