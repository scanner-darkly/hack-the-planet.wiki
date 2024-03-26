*this was written almost 3 years ago for something that didn't work out for a number of reasons, but i wanted to post it here in the hopes that it might be useful or inspiring.*

---

**_Let's break a sequencer._**

We haven't even defined what a sequencer is! you might say. A sequencer is something that _sequences_ events or actions, and the word "sequence" itself implies that we care about the order and the timing of these events or actions. It's the act of placing items on a timeline and then reading or executing them according to that timeline. Sequencers are all around us: any microprocessor is also a sequencer - it executes a sequence of operations. Even a basic timer is a sequencer: it plays a sound after a defined period of time.

Music could be somewhat described as placing music events (like notes) or actions (like changing a synth preset) on a timeline. So it's not surprising that sequencers have been used in music for millennia - music boxes and pianolas are perhaps the most obvious historic examples. Nowadays we have many different kinds: software and hardware, digital and analog, speaking MIDI and control voltage, standalone or built into a software in the form of a piano roll (pianola is where the term actually came from). Distilled to its most basic use, a sequencer is usually something that allows you to program a sequence of notes. We, however, might challenge this notion a little later..

Before we can break a sequencer, we have to build one first. We could break somebody else's sequencer instead (which could also be fun) but for the purpose of this exercise it's easier if we start with our own. And before we start I should say that I have no idea yet what this sequencer will do or how it will work, and discovering that is perhaps the most important part of the process (and something we'll revisit in a bit).

To make things interesting, let's build a real thing. We will use VCV Rack (https://vcvrack.com/) - a virtual modular synthesizer. It's software, so you just need a computer, the main platform is free, and it's easy enough to get started with decent documentation provided and many open source plugins that can be used as examples (or something we can also break!). There are many more platforms available, and it would be impossible to list them all here - and the techniques I will describe can be applied to any of them. VCV Rack uses C++ which is what a lot of other platforms use too, and it should be easy enough to modify the code here for other languages - Javascript, Lua, others.

The first thing you need to do is set up the development environment (often referred to as "toolchain"). This is the least interesting but the most necessary step - and your choice of a platform might also be based on how easy is it to set it up - the good news is that many platforms come with SDKs (software development kits) which simplify most tasks. 

This is also the case for VCV Rack. Start with the prerequisites: https://vcvrack.com/manual/PluginDevelopmentTutorial

Then create a plugin (this is a VCV Rack term for a collection of modules). The easiest way is to use the helper script included with the Rack SDK - refer to the above link for details. Pick a name for your plugin (I'm going to call mine Hack-The-Planet). You can leave the rest of the details blank for now - they can be changed later.

Next, create a module using the same helper script. Since we don't know yet how our sequencer will work, let's just call it Sequencer. You will need a front panel - you can follow the tutorial and make your own (which can also be excruciatingly fun) but I'll save you the time - just grab one here: https://raw.githubusercontent.com/scanner-darkly/hack-the-planet/main/res/Sequencer.svg (it's just a grey rectangle for now, we will add controls later in the code).

Once the helper script runs, it will create source files for the module, and it will print the following advice:

```html
To enable the module, add
extern Model *modelSequencer;
to plugin.hpp, and add
p->addModel(modelSequencer);
to the init() function in plugin.cpp.
```

Do that and then try and build it by executing `make install` command. This will compile the source code, and if successful, it will also place the newly built plugin where VCV Rack can find it. Launch the Rack, and you should see your plugin under the name you chose - exciting! Even if all it is is just a big grey rectangle that does absolutely nothing. **Seriously, if you got to this point it means all kinds of exciting doors just got unlocked for you.**

It might also be a good idea to add your module to a git repository. As we want to spend the time breaking a sequencer, I won't get into details - but here is a quick breakdown on how to add your new plugin to github:

- Create a new github repository. Don't create a `.gitignore` file when prompted - the helper script should have already initialized a git repository in your module folder and created the file for you.
- Add your github repository as a remote by executing  `git remote add origin https://github.com/scanner-darkly/hack-the-planet.git` (replace the link with your own)
- Switch to main branch: `git checkout main`
- Grab the latest from the remote (in case you added readme or license files) by executing `git merge`
- Stage local files: `git add -A`
- Commit them: `git commit -m "add source"`
- Finally, push to the remote: `git push`

You can use my repository as an example of what yours should look like at this point: https://github.com/scanner-darkly/hack-the-planet/commit/b862c245a1273364635144cbadfc096e2df21894

**_Let's build a simple sequencer now._**

The helper script generated the initial module source code for you, located in `src/Sequencer.cpp` file. Open it in a text editor of your choice. It looks nice and tidy now that it only has the basic scaffolding. I like to think of a piece of code as a house - as it grows, keep rearranging it so that everything is organized and you can find various parts easily - you'll appreciate it when you come back to it later. 

What do we need for a basic sequencer? Let's keep it as simple as possible - eight steps, each step controlled with a knob. We need an output jack, for obvious reasons. Let's also add an input jack for clocking - we could clock it internally, but it's a modular, so we can just use another module for that. As this is not a tutorial on how to create VCV Rack modules, I'm going to skip the details on how to create controls - take a look at this changeset instead: https://github.com/scanner-darkly/hack-the-planet/commit/d07175087c97d64932679b745d2353a3fc8c609d (this is one of the benefits of using a code versioning system like git - it's easy to see what was changed exactly in each commit).

Add the lines and try the module now - you should see this:

![vcvrack panel|690x480](upload://x8cTwMbMvW9wmkuZI5VdXMO6G7l.jpeg)

At this point it doesn't do anything yet - so now we finally get to write some proper code! Which brings us back to defining what is it that our sequencer does. It's a simple eight step sequencer, and we've got eight knobs that determine values for each step. Whenever a clock trigger is received, we should move to the next knob and output its value. This means we need something to keep track of which step we're on. We'll store it in a variable (it should be included in the struct definition):

```C++
    int currentStep;
```

We need to initialize it before it can be used:

```C++
    int currentStep = 0;
```

We need to increment it on each step and reset it back to zero once it reaches step seven:

```C++
    currentStep++;
    if (currentStep > 7) currentStep = 0;
```

And we need to update the CV output based on the value of the knob determined by the current step. Let's use a function for it - this will keep things tidy. I'm going to take a shortcut again and point you to the change (you'll notice I've also added small lights to indicate the current step): https://github.com/scanner-darkly/hack-the-planet/commit/f76351373e6253e5c4e7de07fbdf821efe6d604b

We now have a working sequencer - you can clock it with a clock source or even a LFO, and you can connect the output to a 1V/Oct input on an oscillator, and you should hear the pitch change as it steps through the sequence. Now is a good time to pause and talk about what we did: if we strip all the technical details and the set up, our sequencer really comes down to an array of eight values that we step through. **It's marvellous in its simplicity.**

Which is not going to stop us for long - what else can we do? Let's add the ability to change direction, so we can play the sequence in reverse if desired. To move forward, we incremented the current step, to move backwards we will decrement it:

```C++
    currentStep--;
    if (currentStep < 0) currentStep = 7;
```

I'll also add a switch to control direction. Here is the change: https://github.com/scanner-darkly/hack-the-planet/commit/3b6a257927ef713043168fd8310da0e30adbbd3a

One nice thing about this is that we only had to touch the current step variable, and the change was disproportionately small to the usefulness of the feature. You'll find this is often the case - even seemingly complex changes may only need a few lines of code (the opposite can also be true but we won't talk about it).

**_And now, finally, let's break it!_**

It took a while to get here, but this is where the magic starts. Let's think about what we just did: we added the ability to change direction. But if we look at it in more abstract terms: _we identified an aspect of sequencing, and we made it changeable_. We defined our sequencer in this terms: it's an array of 8 values we step through - the unspoken part was “in forward direction”. What we did was make this aspect visible - and controllable. Which, naturally, brings the question: what else can we change? 8 values.. why does it have to be 8? We do need to limit the number of steps just because we need a knob to control each one, but we can make shorter sequences. Let's use another variable for it:

```C++
    int sequenceLength;
```

We'll set it to eight initially and add a knob to control it. Here is the change: https://github.com/scanner-darkly/hack-the-planet/commit/8450a7bd143ad1e392e706a97b8fea56e9bde2de

As you can see, in order to support it, we had to change how we update the current step: for forward direction, instead of checking if the current step goes beyond step seven, we use the new variable (we subtract one since we count steps from zero, so for eight steps we'll have steps 0..7). For backwards direction, we also use the sequence length to determine what step to move to when we go beyond step zero.

In essence, we replaced a fixed value with a variable. Similarly to us making the direction changeable, here we made the last step changeable. Which naturally leads to: why not make the first step changeable as well? Let's do that, and while we do that, instead of using sequence length let's use a variable for the last step. Also, in addition to knobs let's add CV inputs for these values - since they're now controllable, we want to be able to control them with other modules. Here is the change (I've also fixed the location of some of the controls): https://github.com/scanner-darkly/hack-the-planet/commit/1800a10b232a34b60cdd5ae0b5443702047d83fc

What's interesting here: by replacing some of the numeric values with variables, we actually made the intent and the logic clearer. And this is important, because it will give us some clues when we want to break it further. 

```C++
    if (params[DIRECTION_PARAM].getValue() == 1.f) { // forward
        currentStep++;
        if (currentStep > endStep) currentStep = startStep;
    } else {
        currentStep--;
        if (currentStep < startStep) currentStep = endStep;
    } 
```

Now that we've got a fair amount of functionality, let's play with it. I've built a simple patch with a single synth voice: 

![a screenshot of the patch|637x500](upload://6QQxixmulJ3KU8vkZigiYosEPo0.jpeg)

https://www.youtube.com/watch?v=oQmmsqDs84E

Two things stand out. First, the controls for steps are very playable and sound great! Second, if we set the first step to be after the last step, Sequencer stops, or more accurately, gets stuck on the first step. Looking at the above code, it's clear why: with forward direction, we are always beyond the end step, so it keeps resetting to the start step.

We have several choices now. We can declare it a feature, not a bug. We can add some logic to limit values so that the start step is always before the end step. Or we could do something more interesting - let it wrap around the edges, treating the whole sequence as a circle:

```C++
    if (params[DIRECTION_PARAM].getValue() == 1.f) { // forward
        if (currentStep == endStep) {
            currentStep = startStep;
        } else {
            currentStep++;
            if (currentStep > 7) currentStep = 0;
        }
    } else {
        if (currentStep == startStep) {
            currentStep = endStep;
        } else {
            currentStep--;
            if (currentStep < 0) currentStep = 7;
        }
    }
```

Some of the numeric constants returned, but in this case they indicate the actual possible range 0..7. Here is the corresponding change: https://github.com/scanner-darkly/hack-the-planet/commit/0eb97b8d0bff79ce2ad2a435a0f3132104a60326 

Let's try it again. It sounds better, and what's more important, it gives us sequences that we don't expect/plan for when we push it outside of what's allowed (the start step is not supposed to be after the end step!). This was a simple sequencer just a few paragraphs ago, and by changing only two fixed things into something we can control we made it that much more playable.

And since we also have CV inputs for start/end steps, we can plug a LFO and get sequences slowly mutating over time without any manual change. But what if we used the output of the sequencer itself to modulate the steps? 

https://www.youtube.com/watch?v=F264yyu1AcE

What's happening here? The start/end steps are now affected by the step values. By changing the values of individual notes we potentially change the overall sequence itself. The best part is that it's unpredictable. Not strictly speaking, it still follows the algorithm, but it becomes difficult to _plan_ a sequence. What we gain is the fun of interacting with it.

This is a good point to revisit something I said earlier: _we identified an aspect of sequencing, and we made it changeable_. We abstracted a part of its behaviour. Let's do it again, and we might as well get to the heart of it: what about sequencing itself? What is “sequencing”? As the name implies, we create a sequence of notes, and then we step through them in that sequence. How do we make this aspect changeable? We could change _how_ we step through the sequence. Remember how the change we made previously was changing some of the numeric constants to variables? Let's look at that code again:

```C++
    if (params[DIRECTION_PARAM].getValue() == 1.f) { // forward
        if (currentStep == endStep) {
            currentStep = startStep;
        } else {
            currentStep++;
            if (currentStep > 7) currentStep = 0;
        }
    } else {
        if (currentStep == startStep) {
            currentStep = endStep;
        } else {
            currentStep--;
            if (currentStep < 0) currentStep = 7;
        }
    }
```

There is another constant hiding in `currentStep++` and `currentStep--` expressions: we are incrementing and decrementing by _one_. Do we have to? Certainly not. Let's make it variable also. Here is the change: https://github.com/scanner-darkly/hack-the-planet/commit/5452407dd6f21bc359baab26ecada958ffd74479

And this is what the code above looks like now:

```C++
    if (params[DIRECTION_PARAM].getValue() == 1.f) { // forward
        if (currentStep == endStep) {
            currentStep = startStep;
        } else {
            currentStep += step;
            if (currentStep > 7) currentStep = 0;
        }
    } else {
        if (currentStep == startStep) {
            currentStep = endStep;
        } else {
            currentStep -= step;
            if (currentStep < 0) currentStep = 7;
        }
    }
```

https://www.youtube.com/watch?v=bm-zYAUjids

Playing with it, I would say that while it sounds okay, it doesn't seem to add much. That's fine. Remember how I said in the beginning that I don't know yet what this sequencer would do or how it would sound like, and discovering it is perhaps the most important part of building/breaking it? Part of this process is also abandoning ideas that don't seem to add much.

**_Intermission: on listening_**

It is important to distinguish between abandoning ideas and trying to impose your will onto your creation. Sometimes you shouldn't try and force it to sound how you want it to sound but take a pause and _listen_. It sounds cliche, but it's so important it became a regular part of my development process - because it took me to places I wouldn't have discovered otherwise. If you're curious, see my [orca's heart sequencer](https://llllllll.co/t/orca-s-heart/26343) - it taught me several things and I continue discovering new approaches each time I play with it. I mean this literally. It's a mutual process - as you revise the algorithm, you need to play with it, feel it, listen to it. At some points as you try to steer it a certain way you might even feel some resistance, stubbornness - this is usually a sign to pause and listen.

Treat it as an instrument, because it is. Even a simple note generating algorithm is an instrument. When you pick up a guitar, you don't rebuild it into something you want (although you can certainly make mods to it too!). You study it - it informs the way you interact with it. It's not different with a sequencer you write yourself. Another analogy is tuning an instrument - you make changes and _listen_. And just like you would tune an instrument, you can tune an algorithm.

**_Back to breaking things_**

So far we've identified several aspects of sequencing and made them changeable and controllable. These aspects were:
- Direction - sequencer moves through steps in a specific direction, and this aspect defines how we determine the next step.
- Start step and end step - sequences are looped, usually anyway (_this feels like another concept to explore!_), so once we reach an end we restart at another point.
- The step itself - typically, you move left or right by one step. We challenged why it had to be one step, and we made it variable as well.

What other aspects can we identify? Our sequencer reacts to an external clock and advances each time a new trigger is received. Let's challenge the _each time_ part. To do so we'll add a divider and make it variable as well. I will also add a gate output so we can trigger a note (in this patch it means triggering the envelope that controls the volume) - so far I used the same clock source as a gate for the envelope, which is not what we want here (but perhaps another thing to experiment with later). Here is the change: https://github.com/scanner-darkly/hack-the-planet/commit/bf6b33879f4e041569785845c90a2b071d57b2d5

https://www.youtube.com/watch?v=seUjwXD3YH4

It's a useful feature, but similarly to modulating the start and the end steps, it's especially interesting when we use the sequencer output itself to modulate it. What this translates into is the sequencer spending more time on steps with higher values, which creates a different groove that changes as we change the notes.

**_Intermission: sequencer feedback_**

Essentially, we created a feedback patch. Typically, the term is applied to audio feedback, but the same principle applies here - we feed the output into some of the inputs, perhaps with some additional processing applied (we could scale it or invert it or apply a more complex function). This is one of the most fun things to try with any sequencer - you could even try it with a sequencer that only has a clock input, by clocking it with a clock source that has a CV control over its frequency and modulating that frequency with the sequencer CV output:

https://www.youtube.com/watch?v=gOTUFSkQ8eE

There are similarities between audio feedback and sequencer feedback: both can produce complex results from simple configurations, both can be unpredictable and in some cases can become unmanageable, and both benefit from fine tuning the amount of feedback.

Sequencer feedback is a great way to practice listening: create several feedback paths and then play with each finding a range of feedback that produces interesting and usable results. Once you do, this might be something that could become part of the sequencer implementation itself. Instead of patching the CV output into the divider input, we could do it internally in the code, and provide a knob or a slider to control the amount of feedback. Doing it in the code means we could limit the range of feedback to what we found to be useful / playable. And making it a dedicated control turns it into a performance aspect, which is what also makes our sequencer an instrument.

**_Back to breaking things_**

There are other aspects we could discover and make changeable. The main principle (which I like to apply to other things as well): question everything. Break every rule, including the ones you made up. We've been identifying things that seem inherent to sequencing: direction, start/end point, length. Let's go bigger: what is sequencing? It's really taking a set of predefined notes and arranging them in a sequence.

Do these notes have to be predefined? We select them with the knobs. Now imagine a network sequencer: two people using two instances of the sequencer at the same time, and when you move a knob in your instance, it also moves it for your opponent. You could have completely different patches, and you don't know what the other patch sounds like but you can change notes in it - and same for your opponent. You could work together, or you could intentionally fight each other (it's like a battleship game sequencer - and now I wonder what that would look like!).

Further: knobs? Why do we have to have knobs? A knob can only determine one note. Let's replace each note with a full copy of our sequencer, and make it so that when it gets to that step, it plays the internal sequence. Fractal sequencer. Sequence sequences, not notes. 

Did we say notes? What _is_ a note? It's a concept that combines several things really: pitch, duration, sometimes loudness. Nothing says these have to stay connected. We could deconstruct this notion too - as a matter of fact, we already do in the sequencer we built - gate is generated separately from pitch, and we could do some interesting things with it - like make it proportional to the current step number. Separating them also identifies various domains: there is the pitch domain and there is the temporal domain. So far we only played with the latter. We could do something for the pitch domain: instead of outputting the current step value, we could use the current step plus the previous step. Changing any step then would affect two pitches instead of one, and this could be interesting because changing the direction / start step / end step - something we could already do - could also change the pitches being produced.

What if we sequence actions, not notes? Changing a pitch is an action. Changing direction is an action. Every interaction with a sequencer is an action of some sort. What if we sequenced these actions instead? We define pitches, and then we step through this sequence:
- Swap notes one and four
- On every eighth step, change direction to the opposite
- On every fifth step, add a semitone to the current step if direction is forward, subtract a semitone if direction is backwards.

Anything and everything can be challenged - including the very notion of our participation in the process of sequencing.

**_Intermission: sequencing vs generation_**

Let's say we have a sequence of 8 steps. Each step has a value (pitch) and is numbered from zero to seven. We are stepping through these values consecutively according to their number: 0, 1, 2, 3, 4, 5, 6, 7. Now, let's take all of the pitch values (there will be eight or less, if some steps share the same value), arrange them in order, remove duplicates and assign numbers to them instead. We've got what is essentially a _scale_. Now if we replicate the same sequence we had using the scale indexes we'll get something like: 5, 4, 4, 6, 2, 1, 3, 0. Why would we do that? Well, actually this is how you would “sequence” something like a glockenspiel. You do it by selecting the order of notes that are physically arranged in the descending order. To make a glockenspiel work like our basic sequencer we'd have to take the keys off and rearrange them, so that when we strike them from left to right it would play our sequence.

Seen this way, sequencing is not necessarily “writing” a sequence but rather choosing the order of notes from a preselected set. As a matter of fact, there are sequencers that separate the process of note selection (or give you a choice from a number of predefined scales) and the process of determining the order these notes are played in.

Let's say instead of determining the order directly, we control some parameters that determine the order. Make Noise René sequencer is a “Cartesian” sequencer - notes are arranged on a 4x4 grid, and you can control the X and the Y coordinates within this grid which determine which notes gets played. Is this still sequencing? What if we put a ladybug on that grid and let it choose notes? Is this still sequencing? You did select the pitches, after all.

You could also try and sway the ladybug to move in a certain direction (not an easy task based on my fairly extensive experience of interacting with ladybugs), so you could influence that part too. And this is why the line between generating sequences or sequencing manually doesn't exist, otherwise we'd have to say that you only truly create original melodies by playing a unitar or a theremin. The degree of your participation can vary, but it's the interplay between you and the instrument (and yes, I insist sequencers are instruments) that creates the resulting sequence. 

Even with a sequence being fully generated by an algorithm, you still influence the algorithm parameters. The more you play it, the more you'll be able to predict how it will react - it's that mutual learning/teaching process I mentioned earlier. Guitar informs you how to play it. So does the algorithm.  And so does the ladybug!

**_Back to breaking things_**

At this point you would be justified to say: _we are still building a sequencer, not breaking it_. Fair enough. Let's abandon our rational (up to this point) approach and _break things_. I mean it. Let's introduce bugs. You could use the simple sequencer we built but I'm afraid it's a bit too simple for that - you can't really smash things in an almost empty house. Thankfully, there are many open source sequencers for VCV Rack - use one of them.

Start by looking for seemingly arbitrary numeric values sprinkled in the code and change them to other arbitrary values. More often than not, it'll break things to the point of making it unusable, but it's easy enough to try and see what happens (one of the benefits of using VCV Rack for this is that the cycle of change/build/try is quick).

Well organized code will have dedicated functions for various actions - there could be a function to play a note or a function to advance a step. And we can certainly take advantage of that! Rearrange some functions. Call them from random places. In a way, these functions represent various aspects of a particular sequencer, which makes it easy for us to deconstruct and rearrange it.

It's like circuit bending hardware, only applied to software. A common thing to do in circuit bending is tapping into various parts of a circuit that are normally hidden and exposing them, connecting them to each other, or replacing fixed resistance with a variable pot (sounds familiar?). Instead of electric current we have numbers, but we could do the same thing - we actually did the same thing already: we added inputs and knobs for start and end steps, which allowed us to control them from another part of the “circuit”, the CV output.

Any fixed number is a potential point to tap into. Change it into a variable or add a control over it. Introduce contamination between different parts of code by changing variables in different functions. Let's call it a “spooky action at a distance”. Which is a term that is actually used to describe a programming anti-pattern - something you normally want to avoid - but we're breaking things here. We could probably employ other anti-patterns too - worth taking a look.

Another technique could be called synesthesia - we could create connections between completely separate aspects of sequencing. As a matter of fact, we did this already when we modulated the clock divider with the CV output - we connected timing to pitch. We could connect pitch to clock rate too, so as you speed up the clock the pitch gets higher.

It still uses the same algorithm though, we're just changing some of the parameters. So change the algorithm too. Using our simple sequencer as the example - we changed how it steps through a sequence several times. What if instead of changing it we kept the old implementations and used another variable to define which one to use? This is where using functions will be handy too as you could easily create a selector:

```
    switch (algorithmSelector) {
        case 0:
            stepTthroughTheNewWay();
            break;
        case 1:
            stepTthroughTheNewWayWithVariation();
            break;
        default:
            stepThroughTheOldWay();
            break;
    }
```

Stop and test often and listen to quirks, to anything interesting and expand on that. Perhaps it's strange to try and break code considering how much time developers spend looking for bugs and fixing them. But one thing I always enjoy when coding a new project is when you create a bug and it's making sounds you didn't plan for, sounds that will likely not happen again once you fix it. You're hearing the beating heart of your algorithm.

**_Final thoughts_**

I hope this was technical enough to get you started but not too technical to kill the main message here: build and break your own sequencers, there is nothing else like it in music making. 

Make many sequencers. Hell, make a new sequencer for each track - and you'll get an easy way to create variations and perform. Or make a full album by building a sequencer and breaking it.

Listen to them and learn from them. If nothing else, you might get new tools for making music. But there is a good chance you'll create something special and something that wouldn't exist without _you_.