Well, the answer is easy: because of startup time.

At the begining I used GWT to create the web side of my apps. It is a wonderful tool but, as your code grows, compilation times become higher and higher.

It could even take minutes to compile our app, so I searched for solutions.

The solution was to generate a javafx version of our app (from the same source code).

So, we could run our application with javafx with a minimal startup time and deploy later to web (with long compilation times, etc).

If you count how many times you restart your application during your work time you can understand it worths it.

## Disclosure
It's true that by using Vaadin we could also avoid transpiling our code to javascript and so we get faster startup times but, anyway, I always liked to avoid depending on any particular technology.

Technology independence is one of the principles of this framework, and I think it is something we should keep as far as possible.

I justify this point in the following chapter. 