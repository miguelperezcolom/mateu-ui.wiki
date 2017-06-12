This is a typical chapter of any UI framework.

## Threading

Mateu-ui sometimes relies jafax or on javascript, so the same restrictions regarding multithreading that apply to both javafx and javascript apply to mateu-ui.

This means that you should always modify the UI from the UI thread.

## Push

This is something that I wanted to add to mateu-ui. Anyway the result was not stable when shown on web (sometimes the connection was lost and the behaviour was not correct) so I decided to remove it until I find a solution. 