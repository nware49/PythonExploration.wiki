## The Threading Method
- A way of creating separate tasks to run in parallel
- Allows for more than one process to occur at a time
- Could be thought of as another while loop or another main
- Think of it as a large flow chart, these alternate threads can be spawned and terminated, so they basically sprout off from the main program and run in parallel
- Somewhat like importing a function and calling it

### How to Implement It
- Need to `import threading`
- Each thread is defined using `class` and it can be given any name after that
- When creating a thread, there are two main parts, `def __init__(self, ...):` and `def run(self):`
- Functions are defined with def
- The threads can then be run later on in code, and referenced at any time, they essentially become their own definitions of tasks
- They can also be terminated, so that they feed back into the main program
- To spawn a thread, you can use the command start() which uses your new run() method

### Known Issues/Difficulties
- Threads are more difficult to terminate or quit
- They run in parallel, so they can develop their own issues while the program continues to run
- Communication with them after spawn is more difficult
- Indicators should be added to terminate a thread
- It would be helpful if I added exception handling to each thread, so that if the thread encounters an issue, it may return an error code or other readable message

### Terminating Threads
- A timeout can be used to kill a thread, when it expires, the thread will terminate
- If a thread is a daemon thread, it will be terminated when the main is terminated
- The thread can be told to terminate if you give it the ability to recognize an indicator or condition that tells it to terminate
- The issue is that the thread may not always be "looking" for this change in an indicator, and this can result in missed signals
- After experimentation, I found that `return` can be used to exit a thread, however it was not documented in the .threading docs
- Despite the thread.start() command used to begin a thread, there is no thread.stop() command or any of this kind to be used for terminating threads
- If the thread exhibits a while loop, a variable condition can be looked for each time the while loop is executed, and if the state changes, the loop can be told to break and then return to the main
- Currently return it the best way of terminating threads