This is a typical chapter of any UI framework.

In mateu-ui they are not supported.

Here comes the explanation...

## Threading

Mateu-ui sometimes relies jafax or on javascript, so the same restrictions regarding multithreading that apply to both javafx and javascript apply to mateu-ui.

E.g. this is why we work asnynchrounously when calling the server.

This also means that you can use threads, but you will not be able to update the UI from there.

This is so beacause of the Vaadin port, as UI is only updated with the response of the events sent to the server. When using the Vaadin port there is no UI thread, so once a call to the server side is over there is no way to update the UI. 

The only way to achieve this was by using push but, as you will see below, I had to discard push as it was not stable enough.
 
As we can not warranty that we have a UI thread for every port it's better to leave this feature out.

Actually, I have never missed it in my mateu-ui projects.
 

## Push

This is something that I was very interested to add to mateu-ui. 

I usually use push notifications to tell the user how a long process is running, so that he can see that something is actually going on instead of a boring "please wait..." message. 

Anyway the result was not stable when shown on web (sometimes the connection was lost and the behaviour was not correct) so I decided to remove it until I find a solution. 