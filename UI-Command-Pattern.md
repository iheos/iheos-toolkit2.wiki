I have introduced the Command Pattern into the interface between the GWT UI and the server.  This offers several benefits:

* Requests can include values that keep the UI and the server in sync.  The key values are current environment selection and current test session.  When the user is not focused on the toolkit UI the web session with the server can timeout.  The server looses context but the UI does not know this.  The next request made to server assumes an intact session.  The typical error message to see is Environment Not Selected.  This is very confusing since the UI still displays the correct value but the server has "forgotten" the value.  Using the command pattern, these values are included in every request to the server.

* Centralized error handling - each server call coded in a tool has its own error handling.  This makes it very hard to have a consistent UI style.

In this interface style, each call to the server has one parameter and one return value.  The single call parameter is a class with base class CommandModule<C> where C is an instance of ToolWindow. This class intercepts the normal GWT onFailure and onSuccess callbacks and replaces them with its own onFailure and onComplete.  Every use of a command must supply the onComplete method to capture the response message.  OnFailure defaults to a common error handler but can be overridden by the user.

