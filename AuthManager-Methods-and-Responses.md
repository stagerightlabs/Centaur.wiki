Below is an API reference for the Centaur ```AuthManager``` class.  Many of these methods are wrappers for their corresponding [Sentinel](https://github.com/cartalyst/sentinel/blob/2.0/src/Sentinel.php) counterparts. To see examples of ```authManager``` usage you can take a look at the [example controllers](https://github.com/SRLabs/Centaur/tree/master/src/Controllers) in this package.  

Each method returns an instance of the [```Centaur\Replies\Reply```](https://github.com/SRLabs/Centaur/blob/master/src/Replies/Reply.php) class, which is essentially just a data transfer object with some convenient helper methods.  There are three different types of Reply object: ```SuccessReply```, ```FailureReply``` and ```ExceptionReply```.

## authenticate()
public function authenticate(__$credentials__, __$remember__ = false, __$login__ = true)

- __$credentials__: an array containing the credentials for the user attempting to authenticate.  Usually this will be "Email" and "Password. 
- __$remember__: a boolean value indicated whether or not a "remember me" cookie should be created for this user.
- __$login__: a boolean value indicating whether or not this user should be logged in once they have been authenticated.  More often than not you will want this to be ```true```.

Returns ```Centaur\Replies\Reply```: 
- ```$reply->isSuccessful()```: Returns true if the authentication was successful
- ```$reply->getException()```: If an exception was thrown, returns the exception object. 
- ```$reply->message```:  A helpful message that you can show you user, if you want. 

## logout()
public function logout(UserInterface __$user__ = null, __$everywhere__ = false)

- __$user__: An instance of the user model to be logged out.  If no user is specified, Sentinel will assume you want to log out the current user. 
- __$everywhere__:  Sentinel supports multiple login sessions; passing ```true``` here will terminate all sessions for the given user. 

Returns ```Centaur\Replies\Reply```: 
- ```$reply->isSuccessful()```: Returns true if the logout was successful
- ```$reply->getException()```: If an exception was thrown, returns the exception object. This is unlikely.
- ```$reply->message```:  A helpful message that you can show you user, if you want. 

## register()
public function register(array __$credentials__, __$activation__ = false)

- __$credentials__: an array containing the credentials for the user attempting to authenticate.  Usually this will be "Email" and "Password. 
- __$activation__: Passing a ```true``` value here will tell Sentinel to automatically activate the user once they have been created. 

Returns ```Centaur\Replies\Reply```: 
- ```$reply->isSuccessful()```: Returns true if the logout was successful
- ```$reply->getException()```: If an exception was thrown, returns the exception object.
- ```$reply->message```:  A helpful message that you can show you user, if you want. 
- ```$reply->user```: The newly created user object
- ```$reply->activation```: The activation object for the new user. See more about Activations [here](https://cartalyst.com/manual/sentinel/2.0#activation).

## activate()
public function activate(__$code__)

- __$code__: An [activation](https://cartalyst.com/manual/sentinel/2.0#activation) code for the user we are trying to activate. 

Returns ```Centaur\Replies\Reply```: 
- ```$reply->isSuccessful()```: Returns true if the logout was successful
- ```$reply->getException()```: If an exception was thrown, returns the exception object.
- ```$reply->message```:  A helpful message that you can show you user, if you want. 

## resetPassword()
public function resetPassword(__$code__, __$password__)

- __$code__: A [Reminder](https://cartalyst.com/manual/sentinel/2.0#reminder) code for the user that is trying to reset their password
- __$password__: The user's new password.

Returns ```Centaur\Replies\Reply```: 
- ```$reply->isSuccessful()```: Returns true if the logout was successful
- ```$reply->getException()```: If an exception was thrown, returns the exception object.
- ```$reply->message```:  A helpful message that you can show you user, if you want. 