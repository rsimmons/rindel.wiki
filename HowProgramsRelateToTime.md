# How Programs Relate To Time

Interactive/reactive programs can be classified into one of 3 different kinds based on how they relate to time. To decide which kind a program is, we can ask "How does the program run (update its output or internal state) when time advances?" We get basically one of 3 answers:

## Kind 1 - Event Driven

Programs of this kind don't explicitly reference time, and don't run/update just because time moves forward. They only update upon incoming events like keyboard or mouse input or network data arriving. Examples of this kind are:

- An app that counts mouse clicks, displaying the current running count
- An app where you enter a URL and press a button, and it does an HTTP GET request of that URL, displaying the raw result
- A simple text editor (unless they implement animations such as blinking cursors)

## Kind 2 - Scheduled With Timers

Programs of this kind generally call runtime or OS library functions that let them schedule a callback, message, or timer event to occur at a specific future time. When the timer goes off, the program may do some updating and then schedule another timer. In Javascript, this would be done with calls like `setTimer` and `setInterval`. Examples of this kind of program are:

- A clock display that updates with second precision
- Programs displaying animations that update discretely at a known future time, e.g. a cursor that links once per second
- Games that limit themselves to update no faster than a certain "frame rate"

## Kind 3 - Continuously Running

Programs of this kind are continuously running/updating, presumably because they want to display constantly-changing (time-dependent) output. Some programs are implemented as Kind 3 when they could have been implemented Kind 2, in which case they tend to waste CPU resources by actively "spinning" or "polling". In Javascript, this kind of program can be safely written using `Window.requestAnimationFrame()`. Examples of this kind are:

- Most action-oriented video games, which re-render display frames as quickly as possible
- *TODO: another example*

## Mixing And Changing Kinds

*TODO: explain how programs could dynmically switch kinds, and how later kinds sort of subsume earlier ones*