The Question Controller, Service, and Repository all work together to create a standard REST service. The purpose of this service is to work with the front end to allow users with the proper permission, to add questions to the database. 

The Question Controller has one URL mapping location and that is at "/question". Now the question service is not a complete REST service as there is only two things we can do with it. We can use a GET request to receive all the questions in the database, and a POST request to insert a single question.

This service does not allow us to get individual questions out of the database ("/question/1" is not a valid endpoint). So far this has not been implemented as that functionality was not needed at the time this documentation was written.

Now the purpose of each of the methods in the Question service are self explanatory, as long as you understand the basics of Spring MVC and Spring Data. For any non-standard implementation of these, I will give a brief explanation.

**public void postQuestion(@RequestBody String s)** - In the QuestionController<br>
What is important about this method is that we use @RequestBody String instead of @RequestBody Question. The reasons for this is because it isn't possible to send a Question object from the front end without the bucket field being null (which we need to not be null). Using an Object Mapper we can pull the data we need from a JSON string. This also allows us to pass and integer for a bucket, which we can then use the Bucket Service to get the actual bucket object that we can then add to our question before saving it in the database.
<a href="https://ibb.co/4NHrM5X"><img src="https://i.ibb.co/9Y752C1/Object-Mapper.png" alt="Object-Mapper" border="0"></a>

**public void Question[] getQuestions()** - In the QuestionService<br>
If we look at the structure of our objects, specifically Question and Bucket, we can see that we have recursive objects going on. A Question has a Bucket field that it eagerly loads, and a Bucket has a List of Questions that it eagerly loads also. That is why we create a separate array of Questions, instead of just converting the List of objects we get from the database into an array, and then returning that.
In this method we create a separate array of the same size, iterate through it assigning needed values, and then return that. If we try to change the data of the array we converted (such as setting a Questions bucket field to null) instead of assigning it to a new array, **that data will also change on the database!**
<a href="https://ibb.co/bKb7Zwz"><img src="https://i.ibb.co/2kZ5QVg/Question-Service.png" alt="Question-Service" border="0" /></a>