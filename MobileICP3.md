Introduction: In todays lesson we learned how to do some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

Objective: Create a mobile application. The main activity should be a list of earthquakes with information as shown below. On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser. 

Approaches, methods: I first create a URL from the requestUrl string and make a GET request to it. Then I read from the Url Connection and store it as a string(jsonResponse), Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them Add each earthquake object to the list(earthquakes) and return it then I finally added internet permission.

Workflow: First we learned how create a url from the request url string and make a get request to it. Then we learned how to read the url connection and store it as a string, finally we learned how to parse it.

![](https://github.com/skbgff/WebMobile-2019FallMichael/blob/master/2019Fall-Web/Mobile_Lesson3%202/Screen%20Shot%202019-11-15%20at%2010.53.33%20PM.png)

![](https://github.com/skbgff/WebMobile-2019FallMichael/blob/master/2019Fall-Web/Mobile_Lesson3%202/Screen%20Shot%202019-11-15%20at%2010.53.41%20PM.png)


![](https://github.com/skbgff/WebMobile-2019FallMichael/blob/master/2019Fall-Web/Mobile_Lesson3%202/Screen%20Shot%202019-11-15%20at%2010.53.53%20PM.png)






Parameters: create url from request url, read url and store in string, then parse it.

Evaluation: This ICP helped me learn important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

Conclusion: This ICP was very of moderate difficulty and very good practice. I learned alot of JSON and error handling.