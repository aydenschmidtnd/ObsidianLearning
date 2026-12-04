**Creating a System Architecture**

**Page 11-13**
In an embedded system, it is helpful to create diagrams to help you visualize and understand the overall system plus whatever piece you happen to be working on. This can be done either from scratch as *composition*, or it can be done from an existing device/product as *decomposition*. 

Bottom-up design consists of focusing on the low-level pieces of a system first and then connecting them all together to solve a problem as opposed to top-down programming which is the opposite, starting with the system requirements and then breaking it down into smaller and smaller pieces.

There are four different types of diagrams
- Context diagrams
- Block diagrams
- Organigrams
- Layering diagrams

**Page 14 - 25**
*Context diagrams:* Simple diagrams that explain how your system interacts with the outside world.
*Block diagrams:* Diagram that shows your system in an object-oriented fashion.
*Organigrams*: Elements at the top use the elements that are connected to them at the bottom. 
*Layering diagrams*: Similar to organigrams but you instead use layers. Higher layers that use lower layers should be touching each other.

From these diagrams, figure out how you can simplify your system. Remember to design for portability and usability. The diagrams can also help specify how your interface should be. 

Look for how in the diagrams, a task can be split to other people to create independent of other modules. This can help show the interdependencies between modules. Ideally you want there to be well-defined interfaces.

Many embedded drivers are based off POSIX API used to call devices in Unix systems.

The common interface for Unix drivers:
- open: opens driver for use
- close: cleans up driver after use
- read: reads data from device
- write: sends data to device
- ioctl: I/O control and handles the features not covered by other parts of the interface
