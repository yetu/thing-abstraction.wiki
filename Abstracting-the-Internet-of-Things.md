## Introduction

The Internet of Things space is, at the moment, quite chaotic. With hundreds of vendors, each providing their own APIs and libraries to control their devices, the role of an app developer is quite challenging. If we add other, non-device things (such as web services) to the mix, it becomes clear that a better solution is needed.

One of our aims at [yetu](http://yetu.me) is the development of an open platform that allows developers to talk to all the devices and services supported by our system in a seamless way. In the end, we’ll enable developers to write generic applications that can monitor and control any supported device or service in a standardized way without having to know implementation details, as well as allowing to access specific functionality that might not be available anywhere else. We have developed an Abstraction layer that will eventually allow developers to do things like:

* Find all the lamps in a user's home and turn them off at a specific time.
* Get current weather information in a transparent way, whether from a weather service on the Internet or from a connected weather station in the user's own home.
* Find all the temperature sensors in a home (regardless of manufacturer and technology) and create a graphical heat map.

Since we are not talking only about devices, we have decided to adopt the term *Thing* to indicate everything that can be integrated into the system, whether it's a physical device, a web service, or something else. Therefore, this document introduces our *Thing Abstraction*. The basic idea of Things is comparable to the Thing Concept of the [Eclipse Smart Home project](https://eclipse.org/smarthome/) (*ESH*). However, our abstraction is higher-level that of ESH, and imposes a greater degree of standardization than ESH with the aim of simplifying generic Thing access for developers.

Note that whenever we use Thing with a capital T we are talking specifically about Things that are part of the system.

Please note that this is a draft of our Thing Abstraction and, as such, some details might change between now and the moment that it is implemented.

## Design Parameters

These are some of the key parameters we have taken into consideration when designing our Thing Abstraction:

* It has to be flexible enough to abstract not just current Things but also Things that have not been built (or even designed) yet.
* It is important to standardize the functionalities of a Thing, but it is just as important to provide the capability for a developer to access any functionalities that have not yet been included in the Abstraction.
* It has to be easy to understand, both for the App Developer and for the Binding Developer (i.e., the one who is writing the low-level software that actually controls the Thing).
* It has to avoid redundancy. For example, a TV and a lamp can both be switched on. Since the function has the same semantics in both cases, it should be abstracted in the same way. This points towards the need for reusable interfaces.
* A Thing might have multiple functionalities. For example, you might have a wall plug that also contains an LED light and a power meter. In this case, it is necessary to differentiate between "turning on" the wall plug socket and "turning on" the LED light
* It must be possible to access different types of Things that have the same semantics in the same way. For example, an App developer could get the current temperature from an actual temperature sensor in the user's home, or from a web service.
* It must be possible to search for Things of a specific type (i.e., all the lights, all the temperature sensors, etc... ) and talk to them in the same way.
* There are common functions that have nothing to do with the main functionality of the Thing, but with the technology it uses to connect to the system (i.e. ZWave, Bluetooth, WiFi, Zigbee, ...). The Developer might also wish to access this information.

## Elements of the Thing Abstraction

Our Thing Abstraction is composed of several abstraction layers. The Thing Abstraction for a specific Thing is implemented by the Binding Developer and used by the Application Developer or by automated rules (we'll talk about rules elsewhere).

### Thing

A *Thing* is the highest layer of abstraction. It can be a physical device, or perhaps a grouping of all of the different entry points to a web service. When talking about a physical device, it is something that cannot be physically split and that has a specific location where it is placed. It is also the thing that the system actually connects to.

As mentioned in the Introduction, this is comparable to the Thing Concept of ESH.

### Component

A Thing might have multiple functions which can have different or similar functions. For example, in the case of the aforementioned wall plug that also provides an LED light, there are two components that you can "turn on": the light and the plug itself. Therefore, we have introduced the concept of a *Component*. A Component is a part of a Thing that can be accessed in an unambiguous manner and can usually be mapped into the Thing's coarse-grained functionalities. A Thing can have one or more Components. In the wall plug example, it would be composed of three Components:

* The socket (main wall plug functionality, which can be turned on or off)
* The LED light (which can be turned on or off and perhaps you can change its color)
* The power meter

It is the responsibility of the Binding Developer to indicate which Components a Thing is composed of.

### Component Type

Each Component has a *Component Type* which indicates what is its function. The idea is that a developer might search, for example, for all Components of type Lamp regardless of whether the Thing has other functionalities, and expect to receive back a list of Components of type Lamp in the user's home. The list of Component Types will be curated and standardized (i.e., a Binding Developer has to use one of the predefined Types) to allow App Developers to write an App that can interact with different Things regardless of their physical characteristics.

The Component Type can also be used by App Developers to select which icon to show the user in the UI.

 In the wall plug example:

* The wall plug itself would have the Component Type *Socket*.
* The LED light would have the Component Type *Lamp*.
* The power meter would have the Component Type *Sensor*.

The Binding Developer is responsible for indicating the Component Type of each Component that a Thing is composed of.

### Capability

While the Component Type indicates what a Component is good for, a *Capability* indicates what you can do with it. A Capability is composed of one or more *Properties*, *Actions* and/or *Events* (see below), and it acts like an interface for the Thing. Like the list of Component Types, the list of Capabilities will be curated and standardized so that app developers can be assured of being able to work with different Things in a homogeneous way. To ensure a standard way of interacting with different Components, each Component Type references at least one Capability. However, the Binding Developer can indicate that a specific Component has additional Capabilities not indicated in its Component Type. In the wall plug example:

* The Component Type *Socket* would have the Capability *Switchable*, meaning it can be turned on or off.
* The Component Type *Lamp* would also have the Capability *Switchable*, since it can also be turned on or off.
* The LED light Component would have an additional *Colorable* Capability, indicating its color can be changed.
* The Component Type *Sensor* would have the Capability *Measurement*, meaning it measures something and has a value.

We have taken the convention of using adjectives for Capabilities that imply performing actions on a Thing, and nouns for Capabilities that involve only getting information from a Thing.

As mentioned above, a Capability is composed of one or more Properties, Actions and/or Events.

### Properties

A *Property* is a data value that can be read from and/or written to. It has a data type and a unit in which it is presented. Instead of containing actual units, we have decided to always use the [International System](http://en.wikipedia.org/wiki/International_System_of_Units). This eliminates any ambiguity for the developer and makes it easier to build apps that can be used in any country. For example:

* An electric power meter might provide a read-only property of type Number with the unit Electric Power (which will always be in Watts).
* A temperature sensor might provide a read-only property of type Number with the unit Temperature (which will always be in degrees Celsius).
* A thermostat might provide a read-write property of type Number, again with the unit Temperature.

### Actions

An *Action* is something the developer can tell a Thing to do (aside from changing the value of a property). For example:

* A webcam might provide an Action to capture a picture.
* An electrical consumption meter might provide an Action to reset its count to zero.

One of our guiding principles is the elimination of redundancy. For example, instead of a lamp having a read-only Boolean property to read the current state and the actions “turn on” or “turn off”, it would have a single read-write Boolean property.

### Events

An *Event* is something that is generated by a Thing when something happens, that is not linked to a Property changing value. For example:

* A webcam might send an Event when it has captured a picture.
* A battery-powered device might send an Event when it periodically wakes up from sleep mode.

Also, all Properties will implicitly trigger events whenever their values change. In the Thing Abstraction we have not specified these Events, only those that are not associated with a Property.


