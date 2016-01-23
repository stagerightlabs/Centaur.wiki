The methods in the ```authManager``` class all return instances of the ```Centaur\Replies\Reply``` class, which is designed to be a general purpose data transfer object with a few Laravel niceties thrown in for good measure.  There are three types of ```Reply``` object: 

- ```Centaur\Replies\SuccessReply``` - Returned when the requested action was accomplished successfully.  
- ```Centaur\Replies\FailureReply``` - Returned when the requested action failed.
- ```Centaur\Replies\ExceptionReply``` - Returned if the requested action caught an exception.


## Api

### $reply->isSuccessful()
_Returns: Boolean_

Indicates whether the requested action was successful.


