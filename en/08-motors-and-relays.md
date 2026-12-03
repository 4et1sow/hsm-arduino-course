[Introduction to state machine programming (HSM) for Arduino]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net, Anita Khodova anita-hodova@inbox.ru, and Gleb Chekmarev gl.chekmarev@yandex.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 8. Controlling external devices: using motors and relays

This is the final lesson of the course. In it you will reconstruct the logic of how state
machines run, practice the key concepts of state machines (process, state, event, and
others), and connect the control of an autonomous system with the physical processes in
the surrounding world that the system has to take into account in its work. In the
practical part we will build a prototype of a greenhouse that waters its plants.

## Theoretical part

### 8.1. The smart greenhouse as a cyber-physical system

In the previous lessons (see [Lesson 6 "How a microcontroller works. The C++ language for
programming microcontrollers"](06-mcu-and-cpp.md)), we used the smart greenhouse as an
example for writing a simple program that switches between the day and night modes.
However, growing crops properly requires a much more complex system made of various
autonomous modules, each with its own function: measuring the environment, controlling
pumps, and so on.

Such systems, which digitally control processes in the physical world, are called
**cyber-physical**. Cyber-physical systems have a number of characteristics shown in the
diagram below:

![Characteristics of a cyber-physical system](images/cybphy-systems.png)

Every cyber-physical system—and the smart greenhouse is no exception—is created and
programmed on the basis of a particular view of the world or, in scientific terms, an
*ontology*. Depending on the ontology, a programmer may create completely different
control programs.

For example, in agriculture we can see two diametrically opposed examples that require
very different control systems:

- **Industrial agriculture**, where we need to minimize the variety of living species in
  the area so that no pests or pathogenic bacteria bother the plant. Such a system is
  judged by the biomass it produces.
- **Nature-aligned agriculture**, or *permaculture*, where people grow plants by
  recreating natural ecosystems: for example, they plant several varieties of the same
  plant together and attract natural pest fighters such as birds.

Let us take the smart greenhouse as an example and describe its control with a state
machine.

### 8.2. Infographic of the smart greenhouse operation

**Figure A** shows a diagram of the smart greenhouse:

![A. Diagram of the smart greenhouse](images/greenhouse.svg)

The smart greenhouse is controlled by an autonomous system that relies on data from a
thermometer, a light sensor, and a soil moisture sensor. The system controls ventilation
and soil watering, providing the right conditions for growing the crop.

> **Question:** Which ontology do you think this greenhouse model is based on—industrial
> or nature-aligned? Why?

Here is a task about this greenhouse for you to solve:

> **The smart greenhouse at work**
>
> Here is a greenhouse (Fig. A) programmed in the state machine language. The upper graphs
> (Fig. B) show the readings of the sensors that measure the sunlight brightness, the
> temperature in the greenhouse, the soil moisture, and the amount of water in the tank.
> The lower graphs (Fig. B) show how the greenhouse systems worked: how the windows opened,
> how the fans and the pump were switched on, and so on. Using the available greenhouse
> control commands and the available timer event (Fig. C), draw a state machine diagram
> that can implement this greenhouse control sequence.

#### Additional figures for the task with explanations

The full graph of the smart greenhouse system parameters is shown in **Figure B**:

![B. Graph of the smart greenhouse parameters](images/greenhouse-graphs.svg)

The graph shows how the following parameters change over 2½ days:

- light level;
- air temperature in the greenhouse;
- soil moisture in the greenhouse;
- water level in the tank;
- fan state (on/off);
- window state (fully open/half open/closed);
- pump state (on/off);
- low water indicator (lit/not lit).

**Figure C** shows the legend and the available events and control commands:

![C. State machine diagram legend, events, and commands](images/greenhouse-legend.svg)

Besides the general state machine elements, it shows the commands and the timer event
included in the state machine diagram.

Using the graphs, draw a state machine diagram for this greenhouse. We recommend that you
first try to solve the task on your own and only then look at our solution.

### 8.3. Solving the smart greenhouse task

Drawing on the experience of [Lesson 4](04-hsm-language.md), let us split the solution
into several steps.

#### Step 1. Identifying the basic relations in the greenhouse control system

A first simple way to describe the control process is to identify the links, patterns,
and meaningful recurring blocks of action for the future program. For example, the graphs
show that the fans and the opening of the windows are linked, and these changes happen
only in the daytime—when certain temperature thresholds are reached. Watering, in turn,
happens at night when the soil moisture becomes low.

> **Question:** Look at the smart greenhouse graphs, which include the measured
> environment parameters and the signs of changes in the greenhouse subsystems. Write down
> as many patterns as you can that link individual values on the smart greenhouse graphs.

The patterns (relations between the values on the graphs) can be divided into the
following five types:

1.  A change in physical parameters leads to a control action (for example, when the
    temperature exceeds 30 degrees, the fan switches on, or when the light level drops
    below 30%, the windows close).
2.  Several control actions happen *simultaneously* (for example, the windows open fully
    as the fan switches on).
3.  A control action leads to a change in a physical value (for example, switching on the
    fan changes how the temperature rises and eventually lowers it, or switching on the
    pump raises the soil moisture and lowers the water level in the tank).
4.  A control action lasts for a certain time (for example, the pump runs for 10
    minutes).
5.  There is an additional condition without which the control action does not happen
    (for example, the pump switches on only at night and no earlier than an hour after
    sunset, even if the soil is drier than it should be).

#### Step 2. Linking the system operation with the HSM diagram elements

Each of these types of patterns corresponds to certain elements and structures of the
state machine diagram language. Let us look in more detail at how the diagram elements
may look for each type.

##### Type 1: Transition

The state changes, and certain actions start to run in the new state.

For this, the state machine may use two *states* (the old behavior and the new one), and
an *event* that causes the change of these states must be defined (possibly with a
condition, written in square brackets). On entry to the new state, the *commands*
associated with this state are executed.

A command or a set of commands can be chosen from the available icons (for example, "Turn
on fan"). But only one event with a condition is available to us—the timer firing.

The most important and creative part here is *choosing the names* of the states, since
they carry the essence of the states that control the greenhouse.

Possible ways of drawing this on a state machine diagram are shown in the table:

| ![](images/hsm-transition-1.png) | ![](images/hsm-transition-2.png) |
|----|----|

##### Type 2: Simultaneous commands

In this case the state machine has a state that combines several different actions. The
commands may run in a certain order or in no particular order. The main thing is that
they must run without delay (for example, switch something on without waiting for it to
finish working).

The table shows examples of more than one command being executed one after another on
entry to a state.

| ![](images/hsm-entry-actions-1.png) | ![](images/hsm-entry-actions-2.png) |
|----|----|

##### Type 3: Effect on reality

This type of dependency is not directly related to the structure of the state machine
diagram. Rather, it says that controlling the greenhouse with the state machine has
resulted in some change in the surrounding world.

The program must contain commands that affect the corresponding measured parameters.

Switching on the fan ![](images/hsm-behaviour-fan.png), as well as an open window
![](images/hsm-behaviour-window.png), lowers the temperature.

Switching on the pump ![](images/hsm-behaviour-pump.png) raises the soil moisture.

##### Type 4: Duration in time

The state is associated with performing some action, which has to end after some time.

For this, the state machine may have two states that change when a timer event fires.

If a command that starts some work was executed on entry to the first state, and this
work was stopped on exit from the state, then the timer firing gives us some work
performed for a given time.

The table shows examples of how a continuing process can be started and stopped:

| ![](images/hsm-process-1.png) | ![](images/hsm-process-2.png) |
|----|----|

##### Type 5: Conditions

Conditions for state changes in a state machine can be implemented in different ways; two
of them are shown below.

We have already looked at the first way above: a guard condition on an event that could
lead to a transition (for example, the timer firing). Actions can also be performed on
the transition.

The table shows examples of using conditions:

| ![](images/hsm-guard-1.png) | ![](images/hsm-guard-2.png) |
|----|----|

The second way is more interesting and typical of state machine programming. Execution
conditions can be set by higher-level states: if the state machine is in a different
parent state, the event will not fire either.

![A state machine variant with two states](images/hsm-two-states.png)

#### Step 3. Building the state machine structure

Drawing a state machine diagram, like any kind of programming, is a creative process.
When building the HSM structure, we recommend following these principles:

1.  **Hierarchy**—states are nested inside each other. Parent states describe the most
    general characteristics of the system operation, child states describe more specific
    ones. The hierarchy should be reflected in the state names as well.
2.  **Reuse**—if two parts of the diagram perform the same actions, it may be worth
    merging them to get a more compact and readable diagram structure.
3.  **Completeness**—the state machine should describe all the control operations that we
    can find on the graphs.

If you followed our recommendations, you might have got the following diagram:

![State machine diagram for the greenhouse with icons](images/greenhouse-diagram.svg)

Alternatively, the same smart greenhouse state machine diagram can be represented like
this:

![State machine diagram for the greenhouse](diagrams/8/greenhouse2.svg)

If your diagram is different, that's fine. The main thing is that running it (even in
your head) does not contradict the graphs and the design of the greenhouse.

### 8.4. Controlling systems in the real world

In theory, controlling a greenhouse looks quite clear. But how are all these processes
implemented in the physical world? Greenhouses use many of the devices we have talked
about—moisture and light sensors, relay-controlled motors, fans, pumps, and so on. Let us
look at a smart greenhouse prototype using two of its functions as an example—watering
and ventilation.

The figure shows an example of automated watering in the real world:

![An example of automated watering](images/greenhouse-example.png)

#### Watering

For automated watering we need two technical components: a pump that pumps water from a
storage tank and a relay. The relay is one of the oldest electrical devices. It is based
on a coil with a magnet that can move thanks to the electromagnetic effect and switch
between two states.

The figure shows how a relay works:

![How a relay works](images/relay.png)

The control circuit (1) at the bottom supplies a small current to the coil, and the
resulting magnetic field attracts the switch and thus closes the circuit (2). This makes
it possible to fully separate the control and load circuits: for example, the control
circuit can run on the 5 V DC of the Arduino, while the load circuit switches on a pump
powered by 220 V AC (as in an ordinary household outlet in Russia).

Thanks to this effect, relays have become widespread in control devices. In the past,
relays were also at the heart of the telegraph and the telephone. The figure below shows
the 1937 Model K relay device, which was a prototype of a machine able to add single bits
of information:

![A relay for 1-bit addition](images/relay-history.png)

A modern relay is a compact device that can switch several channels.

![A modern relay](images/relay-modern.png)

Let us look at a task on using a relay to control watering.

> **Watering with a relay**
>
> Draw a diagram for a greenhouse that waters plants using a relay: when the button is
> pressed, the water flows; when it is released, the water stops.

First try to draw the diagram yourself, and only then look at our solution.

The most logical and simple solution seems to be two states, "On" and "Off", on entry to
which the pump is switched on and off, respectively. However, we can send such a signal
directly only if we have a special high-level "Pump" component. Imagine that we have no
such component—how then can we start the pump using a relay?

An example of a simple diagram for the pump:

![Hand-drawn diagram for the pump](images/pump-diagram.jpg)

*Labels: ВЫКЛ — Off; ВКЛ — On; ВХОД / НАСОС_ВЫКЛ — entry / pump_off; ВХОД / НАСОС_ВКЛ —
entry / pump_on; КНОПКА_ЗАЖАТА — BUTTON_HELD; КНОПКА_ОТЖАТА — BUTTON_RELEASED.*

Alternatively, the diagram can be drawn as follows:

![Diagram for the pump](diagrams/8/pump.svg)

For this we will use a *digital output* on which we will control the voltage. When the
voltage is high (HIGH), the contact inside the relay snaps shut, letting the current flow
to the motor and the pump—watering takes place. Conversely, when the voltage is low
(LOW), the relay stays in place and no current flows—the pump does not work. The updated
diagram looks like this:

![Hand-drawn diagram for voltage control](images/pump-power-diagram.jpg)

*Labels: ВКЛ — On; ВЫКЛ — Off; ВХОД / НАПРЯЖЕНИЕ_HIGH — entry / voltage_HIGH; ВХОД /
НАПРЯЖЕНИЕ_LOW — entry / voltage_LOW; КНОПКА_ЗАЖАТА — BUTTON_HELD; КНОПКА_ОТЖАТА —
BUTTON_RELEASED.*

Alternatively, the diagram can be drawn as follows:

![Diagram for voltage control](diagrams/8/pump-power.svg)

In the practical part we will try to build the simplest program that waters greenhouse
plants using a relay.

#### Ventilation

For automatic watering an ordinary relay was enough: it works like a switch (apply
voltage—the pump switches on—watering starts; remove the voltage—the pump switches
off—watering stops). For climate control, however, the task gets harder. How, for
example, can we open the window (vent) of a smart greenhouse exactly halfway or smoothly
adjust the fan speed?

For fine adjustment, engineers use a **servo motor**. An example of a servo:

![A servo](images/servo.png)

While a relay simply supplies or cuts off power, a *servo* continuously controls its own
position using **PWM—pulse-width modulation** technology. PWM controls electronics by
changing the duration of current pulses at a fixed frequency.

##### Pulse-width modulation

Look at the graphs below: they show how PWM controls the brightness of a lamp:

![PWM example](images/pwm-1.png)

In the first graph the PWM duty cycle is only 10%. The current pulses are very narrow, so
the lamp barely glows.

![PWM example 2](images/pwm-2.png)

In the second graph the current flows exactly half the time (50% duty cycle)—the pulse
width equals the pause, and the lamp shines at half power.

![PWM example 3](images/pwm-3.png)

And the third graph shows a 100% duty cycle: there are no pauses, and the current flows
continuously. By changing the width of these pulses, we smoothly dose the energy. A person
physically could not do this by hand—the microsecond switching is handled entirely by
PWM.

It is important to note that a microcontroller cannot smoothly change the value of a
direct current: the pin output is always either 0 or the full 5 V. PWM, however, creates
a steady "comb" of five-volt pulses, and by changing the duration of the pulses it makes
the **average voltage** different:

![Comparison of PWM examples](images/pwm-comparison.png)

For example, in the second graph the controller holds 5 V for exactly 50% of the time and
0 V for the remaining 50%. For the device this becomes equivalent to a constant voltage of
2.5 V. Thus, with PWM we control the *average* voltage by changing the width of the
current pulses.

Today PWM is used everywhere:

- **motor control:** PWM signals smoothly change the speed of computer cooling fans, of
  electric scooter wheels (so that they speed up without dangerous jerks), and even of the
  huge motors of subway trains;
- **power conversion:** phone and laptop chargers run on PWM controllers, and special
  devices (inverters) turn the current of solar panels into the usual 220 V household
  supply;
- **brightness control**: LED strips change their light from dim to bright without color
  distortion. OLED smartphone screens work the same way: at low brightness, the pauses
  between pixel flashes become longer, and sensitive people may notice flickering.

> **Try it yourself:** Let us try to catch PWM with our own eyes. To do this, we will run two
> tests with your smartphone:
>
> 1.  "Pencil fan"
>
> > Turn on a white background on your smartphone (for example, an empty note) and turn
> the brightness down to the very minimum (10–15%). Hold an ordinary pencil or pen by its
> tip and quickly wave it in front of the screen like a fan. If the PWM is strong, you
> will see not a solid blurred trail of the pencil but a "train" of several clearly
> distinguishable pencils. If there is no PWM, the trail will be smoothly blurred.
>
> 2.  Test with another phone's camera
>
> > Take a second smartphone, turn on its camera, and point it at the screen of the phone
> being tested (with the brightness set to the minimum). On the camera screen you will see
> black running stripes—these are exactly the phases when the screen goes completely dark.
> The lower the brightness, the wider and clearer these stripes.

> **Try it yourself**: In which of the following cases should the PWM value be set in power
> control:
>
> - controlling a relay that switches a pump on and off;
> - controlling a servo that opens a window to a precise angle;
> - turning an LED on and off with a digital output?
>
> Explain your choice.

## Practical part

For the practical part, you can use any available electronics kit based on the Arduino
controller, or the controller itself with simple electronic components. You can also use
the Cyberiada IDE editor to learn how to work with diagrams, and online Arduino simulators
to assemble electronic circuits.

### 8.5. Assembling the watering system

The task for the practical part:

> **Watering with a relay on Arduino**
>
> Write a program for a greenhouse that waters plants using a relay: when the button is
> pressed, the water flows; when it is released, the water stops. Then assemble the
> circuit on a breadboard with an Arduino microcontroller and test the program.

To assemble the circuit, you will need:

- an Arduino Uno microcontroller;
- a relay module;
- a tactile button;
- a pump (or a motor for demonstration);
- resistors and jumper wires;
- a breadboard.

![Connecting the relay and the pump](images/relay-arduino.png)

### 8.6. Moving the diagram to the Cyberiada IDE editor

Open the Cyberiada IDE editor and create a new file for the Arduino Uno platform. Add the
necessary components and create the program according to the diagram you drew.

## Summing up

In this lesson, you learned about controlling external devices with relays and motors,
including the use of PWM for precise control. You also practiced analyzing complex
systems like a smart greenhouse and implementing control logic with state machines.

This concludes the course. Congratulations on completing it!

## Additional materials

- [Introductory course on digital electronics "Fundamentals of circuit
  design"](https://platform.kruzhok.org/tpost/axxie2oba1-osnovi-shemotehniki) (in Russian);
- McDonald K. The History of the Relay: How the Computer Emerged from Radio, Telephone,
  and Telegraph. Moscow: DMK Press, 2022 (in Russian).
