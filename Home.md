# Welcome to the JarvisBot wiki!
***
## Intro to JarvisBot
### Basic Commands
The commands that have been added so far are as below. These will continue to be updated as they are added:\
\
`!ping` - To get a 'pong' response from the Bot. Mainly used to check if it is online.\
\
`!add {num} + {num}` - You can use this to add numbers. Be sure to keep correct spacing.\
\
`!minus {num} - {num}` - You can use this to subtract numbers. Again, be sure to keep correct spacing.\
\
`!heads` - Random number generator that can help you decide whether it's heads or tails.
### Featured Commands
`!pomodor` - Can be used to create and interact with a Pomodoro timer.
* `!pomodor <time> <rest_time> <cycle>` Command to create a new timer for the specified time duration. **Note** A user may only have 1 timer running. Set `time` to how long you want to work, and `rest` to how long you want rest times between. These are in MINUTES, so use decimals as needed. Set the `cycle` to how many times you want the timer to loop.    
ex: `!pomodor 10 5 2` - Creates a timer for 10 minutes with 5 minutes of rest and will cycle 2 times (30 mins total)
* `!pomodor cancel` This command will cancel your running timer. If you do not have an active timer, you will know.

\
`!activity` - These group of commands can be used to interact with the Activity Log
* `!activity log {number}` 
