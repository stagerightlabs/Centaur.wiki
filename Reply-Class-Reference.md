The methods in the ```authManager``` class all return instances of the ```Centaur\Replies\Reply``` class, which is designed to be a general purpose data transfer object with a few Laravel niceties thrown in for good measure.  There are three types of ```Reply``` object: 

- ```Centaur\Replies\SuccessReply``` - This is returned when the requested action was accomplished successfully.  
- ```Centaur\Replies\FailureReply``` -  



### Api

## resetPassword()
public function resetPassword(__$code__, __$password__)

- __$code__: A [Reminder](https://cartalyst.com/manual/sentinel/2.0#reminder) code for the user that is trying to reset their password
- __$password__: The user's new password.

Returns ```Centaur\Replies\Reply```: 
- ```$reply->isSuccessful()```: Returns true if the logout was successful
- ```$reply->getException()```: If an exception was thrown, returns the exception object.
- ```$reply->message```:  A helpful message that you can show you user, if you want.