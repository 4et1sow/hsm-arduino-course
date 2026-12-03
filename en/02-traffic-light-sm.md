[Introduction to state machine programming (HSM) for Arduino]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net, Anita Khodova anita-hodova@inbox.ru, and Gleb Chekmarev gl.chekmarev@yandex.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 2. State machines for controlling a traffic light on Arduino

This lesson will teach you to communicate with devices in the way that suits them best — through a
control program. And although there are many approaches and programming languages, a
real programmer can always tell them apart and choose the one that best fits each
particular system.

## Theoretical part

To dive into programming the Arduino controller with state machines and take
the lesson online, you can study just the theoretical part of the lesson.

### 2.1. Control programs

We live in a world of complex systems. Even on the way to school we meet plenty of
them — elevators, traffic lights, street lamps, entrance turnstiles. They are often
controlled automatically, without any human involvement: for example, street lamps are no
longer lit by hand — instead, light sensors switch the lamps on at night by themselves. This
level of automation is the achievement of programmers who developed special **control
programs** for such devices.

#### What are control programs?

A program fully controls how a system works. Devices cannot think for themselves — they
execute only the commands written in the program, and only in the order in which they are
written.

> **Try it yourself:** Try to write instructions for a robot that has to make fried eggs from
> three eggs.
>
> Recipes can also be seen as *control programs*. They are written for people, though, not
> for robots. So while the following instructions may be enough for a person:
>
> 1.  Get the ingredients ready: 3 eggs, salt (to taste), a piece of butter.
> 2.  Heat the frying pan, greasing it with butter.
> 3.  Carefully pour in the eggs and salt them.
> 4.  Fry over medium heat for 2–3 minutes until the egg white sets.
>
> A robot cannot cope with this seemingly clear sequence of actions. It hides a lot of things that
> are not clear at all:
>
> - What does "get ready" mean? Get ready where? In what container?
> - How much is "salt to taste" or "a piece of butter"?
> - How do you heat the pan? Where do you grease it with butter?
> - Where do you pour the eggs? How do you do that if they are in their shells?
> - What is "medium heat"? What does "the egg white sets" mean?
>
> A person reading a recipe has experience that helps them understand **what is not
> written directly** — for example, that the eggs have to be *cracked first* and added to a
> pan *heated on the stove*. A robot has no such experience, so the actions for it must be
> described extremely precisely. For example, like this:
>
> 1.  Put 3 eggs on the kitchen table. Scoop 0.5 grams of salt into a teaspoon. Scoop
>     10 grams of butter into a tablespoon.
> 2.  Put the frying pan on the lower right burner of the electric stove. Turn on the
>     stove and set the heat of the lower right burner to "6".
> 3.  Using a spatula, cover the whole inner surface of the pan with a thin layer of
>     butter. Set a timer for 30 seconds.
> 4.  Crack 3 eggs into a separate cup, separating the shells from the white and the yolk.
>     Throw the empty shells away.
> 5.  When the timer goes off, pour the eggs from the separate cup into the pan and cover
>     it with a lid. Set a timer for 2 minutes.
> 6.  When the timer goes off, turn off the stove.
>
> The more detailed your instructions are, the more precisely the robot can carry out your
> task.
>
> **Question:** Could a robot cook fried eggs by following your instructions? What
> clarifications would be useful to add?

[... rest of file omitted for brevity in this call, but I will upload full if needed ...]