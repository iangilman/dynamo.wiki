This page provides a basic introduction to the concept of “systems” as
it is being used in the Dynamo project.

**Systems 101**

The most common definition of a system (see [1][], [2][], [3][]) is
along the lines of<span class="Apple-converted-space">  </span>“a group
of interacting, interrelated, or interdependent elements forming a
complex whole.” Examples of such systems include the human body, the
Solar System, the US federal government, a computer operating system,
and the global CO2 cycle.

There are three essential aspects in this definition:

​1. multiple elements (or parts or nodes or hubs)

​2. interconnection between these elements

​3. a wholeness to the group of elements and connections such that all
the essential elements are included and extraneous elements are not
included.

Here is a graphic that illustrates these aspects:

<span style="font: 12.0px Helvetica">![Pasted Graphic.pdf][]</span>

(Sometimes the term “system” is used as a synonym for “set” – i.e.
simply a group of elements. We won’t be doing that here since for Dynamo
the connections between elements are an essential aspect of what make a
system.)

**Systems 201**

The above definition is a good start and gets us in the right ballpark,
but it leave out some things that are important for understanding
“systems” in Dynamo.

​1. *“Systems” are mental models.* We create them to help us understand
the real world. They are a map and it is important to remember that [the
map is not the territory][]. This may seem like epistemological
fussiness, but mistaking your map for the territory can lead to real
problems.<span class="Apple-converted-space"> </span>

Like maps, system models are a simplification of the real world. This
simplification is generally useful and necessary, but always runs the
risk that important real-world aspects have been left out. This can
blindside you if, for example, the real world changes but your model
doesn’t. In any case, your choice (and it is a choice) of how to do the
*real-world -\> map* simplification will depend on your purpose in
making the model.

Like maps, the boundary of a system model is also a choice, a choice
that depends on your purpose in making the model as well as your
understanding of the real-world dynamics that you are attempting to
model. As with simplification *within* the model, a poorly chosen
boundary can exclude important real-world considerations.

The best way to minimize the risks that come from the arbitrariness of
simplification and boundary placement is by being conscious that the
model is not the real world.

​2. *Systems nest.* Every element in a system model could be a system
within itself – a subsystem. Think, for example of the human body as a
system made up of elements like the digestive system, the circulatory
system, the nervous system, the skeletal system, etc. Each one of these
subsystems is also made up of yet-more-detailed subsystems. For example,
the digestive system includes the mouth system, the stomach, the
intestines, etc. and each of these is further made up of more
subsystems.

I’ve just spoken of all these as if the real body was divided up this
way, but in fact all of these names are just labels in our mental model,
our map, *for* the body. The way we group the different parts of the
body involves some degree of choice. Are the nerves that regulate the
beating of the heart a subsystem of the heart or are they a part of the
circulatory system on a par with the heart-as-muscle or are they not
part of the circulatory system at all? Each of these choices might make
sense depending on the purpose of the model.

Nevertheless, even if there is some arbitrariness to just how we do the
nesting, the principle of nesting is very helpful for our ability to
comprehend systems. Our minds can work with only a limited amount of
information at one time. Nesting allows us to group the world into
understandable chunks.

​3. *Realistic systems are open.* In theory a system can be completely
self-contained with no connection to anything else. This is known as a
closed system. Alternatively, a system can have connections beyond
itself – i.e. be a subsystem of something larger. This is known as an
open system. This is a nice intellectual distinction, but if you are
attempting to model real-world phenomena most of the time you will want
your system model to be open. Another way to say this is that you will
want to treat each system as a subsystem of its context and explicitly
acknowledge it connections to its context.

Here is an illustration of a more realistic system model:

<span style="font: 12.0px Helvetica">![Pasted Graphic 2.pdf][]</span>

You may wonder, "Why not just expand the boundary to include *context 1*
and *context 2*?" Sometimes that will make sense, but then there will be
a still larger context to be considered. In order to keep your system
model manageable you will need to draw the boundary somewhere. Consider,
for example, the human digestive system as an example. This system takes
in food and puts out waste. The food comes from somewhere and the waste
must go somewhere, but those details are not so important if your
purpose is to understand the digestive system. So it makes sense to put
the source of the food and the destination of the waste in the context.
This explicitly acknowledges their role without having to go into their
details.

**Systems 301**

So far I have been describing systems in general terms, but most
*applications* of system modeling are more specific. Let’s look at a
few:

​1. *Networks*

The internet and the road system are good examples of networks. These
are systems where the primary purpose is to enable the movement of
multiple chunks (of information or vehicles) from many starting points
to many ending points. That is, the same underlying infrastructure gets
used to create a lot of different individual pathways. The chunks travel
along the connectors (cables or roads) from one element (routers or
intersections) to the next. Each element has more than two connectors
and so allows a choice for where to go next. In networks, the role of
the element (or node or hub) is fairly simple – just routing. The
connectors are similarly simple – they are just conduits.

​2. *Flow-chart systems*

While there are many kinds of flow charts, the most common types are
built around activity elements and decision elements. That is, an
activity is undertaken and produces an outcome. Depending on the
outcome, a decision is made as to which activity to undertake next.
Here’s an example for the process of driving to a goal:

<span class="Apple-converted-space"> </span><span style="font: 12.0px Helvetica">![Flowchart\_Showing\_Driving\_to\_a\_Goal.png][]</span>

The connectors show which activity or decision needs to be undertaken
next. This kind of system model is helpful for describing,
communicating, and debugging processes that include multiple pathways
depending on the conditions in the system and the outcomes of the
activities.

​3. *Stock and flow systems*

A *stock* is reservoir of some kind, like a lake or a bank account. The
quantity of whatever it contains can go up or down over time. A *flow*
is the movement of contents in or out of a stock. System models that
have stocks as elements and flows as connectors are able to model many
natural systems. Most such models also use a second set of connectors
and elements that carry and combine information. Here is an example from
the system modeling software STELLA:

<span class="Apple-converted-space"> </span><span style="font: 12.0px Helvetica">![nitrocycle.png][]</span>

The rectangles are stocks. The blue double lines are the “piping” for
flows. The circles with handles on the top on the pipes are valves that
control the rate of flow. The blue circles not on the pipes are the
second type of elements and serve to combine or convert information. The
red single lines are the second type of connectors and carry
information.

This type of model (stock and flow) allows for feedback and easily maps
to mathematical equations that can allow simulation. It is a very
powerful approach for the sophisticated analysis of real-world
phenomena.

**Systems 401**

System models can usefully be understood as being composed of up to
three layers:

​1. *The map layer*. This is the graphic arrangement of shapes (for
elements) and lines (for connectors) that show the relationship among
all of these parts of the system. All of the illustrations on this page
are examples of system model maps.

The map layer *by itself* is a powerful aid to thinking. The human
working memory can hold only about four chunks of information at a time,
so it is hard *in your head* to compare and organize the elements in a
system with more than four elements – which isn’t very many. Getting the
elements out of your head and onto a map can greatly expand your
effective working memory. You can do this in part with a simple list of
element names, but lists can’t convey relationships the way that a
two-dimensional map – with connectors as well as elements – can.

For many people in many situations a system model map may be all they
need to gain useful insight. In more demanding or complex situations,
the map provides a great index and overview for the system model.

​2. *The description layer.* All of the maps we have used as
illustrations have labels on the different parts of the map. You can
think of these labels as short descriptions. These many be all that is
needed especially if those using the model have a shared understand of
just what those labels stand for. In this case the description layer is
contained on the map layer.

However, a system model can also serve as a much deeper repository of
knowledge about a system. Each part on a map could be hyperlinked to
descriptions, as extensive as needed, of the nature and role of each
part. This becomes especially valuable for collaborative system models
and when the model serves as a repository of institutional or group
knowledge. In these cases the system map can serve as an index into a
hyperlinked body of material separate (but linked to) the map layer.

​3. *The simulation layer*. When the behavior of the system model can be
represented mathematically, then the equations that represent that
behavior become the simulation layer. This represents the most
sophisticated level of a system model and enables the exploration of the
*dynamics* of the model as well as its structure.

This three-layer breakdown is especially useful for understanding and
assessing both individual system models and system-modeling tools like
software.

  [1]: http://www.thefreedictionary.com/system
  [2]: http://www.merriam-webster.com/dictionary/system
  [3]: http://en.wikipedia.org/wiki/System
  [Pasted Graphic.pdf]: file:///Pasted%20Graphic.pdf
  [the map is not the territory]: http://en.wikipedia.org/wiki/Map%E2%80%93territory_relation
  [Pasted Graphic 2.pdf]: file:///Pasted%20Graphic%202.pdf
  [Flowchart\_Showing\_Driving\_to\_a\_Goal.png]: file:///Flowchart_Showing_Driving_to_a_Goal.png
  [nitrocycle.png]: file:///nitrocycle.png
