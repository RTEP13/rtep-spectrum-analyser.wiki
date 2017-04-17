qt was used for the gui because ...

- cross platform. supported even on the xwindows system which is probably the biggest plus side for using this.
- extensive documentation
- open source

using the layout tools

- good for automatic resizing therefore good on any screen
- 

using widgets, qt classes which already have the functionality written into them

- qt classes already have functionality written into them, you just need to interface
- object oriented means good for creating two plots, three buttons etc which leads on to...

slots and signals

- when objects are interacted with, they generate certain signals
- these signals are then asssigned to a slot, a function, which handles the signal
- good when you might have many of the same objects which you want to interact in different ways

x windows
- not so good for real time fast processing (goal of this project) since ssh is the bottleneck but good for other applications that don't require real time display of data
- also secure
- can be done remotely