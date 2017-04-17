QT was used for the GUI of this project as it is a flexible and portable framework which can be used on a variety of different platforms. The X Windows system also supports QT which means that the application windows can be hosted securely over a network via SSH.

The layout tools provided by QT make it easy to arrange objects in the application so that they may resize appropriately to fit any screen.

In QT, interactions with objects generate signals which are sent to slots via the connect function. This is used in the interaction between the 
slots and signals

- when objects are interacted with, they generate certain signals
- these signals are then asssigned to a slot, a function, which handles the signal
- good when you might have many of the same objects which you want to interact in different ways

x windows
- not so good for real time fast processing (goal of this project) since ssh is the bottleneck but good for other applications that don't require real time display of data
- also secure
- can be done remotely

[![Video demo](https://i.ytimg.com/vi/4PhRXSpjjgg/maxresdefault.jpg)](https://www.youtube.com/watch?v=4PhRXSpjjgg)