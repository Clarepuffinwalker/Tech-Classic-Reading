# vol01: Future-Proof Tech Proposal Writing 101 by Reading TBL (1990)



Hi, this is Clare. Here's my new column: 

**Reading Classics with Clare**

where I'll share my personal reading notes on classic tech articles that have shaped the world we live in today.

_______________________________________________________________________

I started reading Tim Berners-Lee’s ***Information Management: A Proposal* (May 1990)** during a holiday, not to learn web trivia—but to study a rare craft: how to explain something that doesn’t exist yet, in a way that makes other people want to build it with you.

We have AI summaries now. But summaries skip the part that matters: *the writing structure that moves a group from “this is interesting” to “this is worth doing.”* Berners-Lee’s proposal is a masterclass in that structure.

This article is not a technical recap of early hypertext. It’s a reading of the proposal as a piece of engineering writing: how it starts from daily pain, generalizes without losing credibility, limits scope to reduce fear, and uses different layers of language to win both managers and engineers.

 If you’re trying to explain an idea that doesn’t exist yet — especially to advocate to people to collaborate on — this is a template worth stealing.

This notes were made based on the May 1990 2nd version of **Information Management: A Proposal** by ***Tim Berners-Lee*** (or may claimed as ***TBL*** in the content below).  Link down:

https://repository.cern/records/6kxvc-v6203?preview_file=dd-89-001.pdf

Ready? Here we go :) 

_______________________________________________________________________

When I started taking notes on ***Information Management: A Proposal*,** I kept circling back to a deceptively simple question: **who is this written for, and what does the author want from them?**

The moment I ask that, the whole document becomes easier to read. This isn’t “a paper.” It’s closer to a carefully aimed message to a real room of people: CERN managers and colleagues. And the ask is not subtle—Berners-Lee wants support, resources, and attention to build a first version. In modern product terms: he is writing for his users, and his “product” is the proposal itself.

Before reading any pargraph, I did what I always do with anything long: I skimmed the structure first. The table of contents alone already tells a story. It’s not random. It’s a guided argument:

- **Overview** (set expectation)
- **A concrete pain at CERN** (make it real)
- **Why existing solutions fail** (make it inevitable)
- **A solution: hypertext** (introduce the model)
- **Requirements and applications** (prove it’s not fantasy)
- **State of the art** (locate it in a broader context)
- **Accessing existing data** (lower the adoption cost)
- **Conclusion + practical project** (make the ask)

It’s almost boringly classic. And that’s the point: the structure is calm, not flashy. The novelty is inside the model, not in the way it’s presented.

### **The first writing move I noticed: start with pain, then generalize**

In “Losing Information at CERN,” the title itself does half the persuasion. It doesn’t say “A Universal Paradigm.” It says: we’re losing information. Anyone inside a large organization already knows this feeling. Then he widens the aperture gently: this isn’t only a CERN problem—it’s an organizational problem. But he doesn’t jump there immediately. He earns it.

At the same time, he keeps scope under control. He repeatedly signals: this is not trying to replace everything, not trying to build the entire future on day one. That tone matters. It prevents the reader from panicking and mentally filing the proposal under “grand visionary projects that cost too much.”

### **The second move: teach the new model with ordinary metaphors**

When he introduces linked information systems, he doesn’t demand that the reader become a computer scientist. He reaches for something that feels universally legible: circles and arrows. Nodes and links. A diagram you could draw on a napkin.

> We can call the circles nodes, and the arrows links.
> 

And then he does something I love: he refuses to be distracted by detail too early. The “node” could be text or graphics; it could describe a person or an object. The exact content doesn’t matter in the first phase. This is a reading lesson and a writing lesson at the same time: **don’t let the audience derail the proposal into feature talk before the core model is accepted.**

> I'm not over concerned here with whether it has text or graphics or both. Ideally, it represents or describes one particular person or object.
> 

### **The third move: prove why existing systems fail using vivid examples**

This is where the proposal becomes almost manipulative—in the best way.

He doesn’t announce “tree structures are wrong.” He shows why they break in real life. The reader sees an example where a single thread mixes two topics and becomes hard to trace. The conclusion forms in your head before the author says it: **linear and hierarchical structures don’t match the shape of real communication.** ( and he never said that in the article literally, but I feel it as the reader). 

And even note the example he used here, the sender in the mail group using tree structure literally wrote that

> Somehow alt.hypertext does not seem to be the proper place.
> 

Then again the problem of tree structure not sufficient here becomes self-explainery. The most vivid & alive example of problems with current tree structure. 

Same with keywords. The problem isn’t that keywords are evil; it’s that keywords don’t create explicit links, and they depend on shared conventions that don’t reliably exist. **Again, the reader arrives at the conclusion themselves.** The kind of writing invites reader in, but not in a cheap way—it’s inductive persuasion through concrete cases.

### **The fourth move: credibility through a personal experiment**

Only after he makes the reader feel the pain and see the failure modes does he introduce “A solution: Hypertext.” And he does it with a disarming tactic: personal experience.

He talks about building Enquire and mentions it worked in a small group. This isn’t a “trust me bro” moment—it’s a calibration moment. He’s telling his colleagues: I tried a version of this in a similar environment. It didn’t collapse. It helped. It can scale into something larger, but I’m not asking you to believe in magic.

Then he optionally gets technical (hotspots). The presence of detail is also rhetorical: it signals, “I’ve thought about this deeply,” without forcing every reader to follow every technical branch.

### **The fifth move: translate the idea into organizational requirements**

In “CERN Requirements” and “Specific Applications,” the proposal changes voice. It becomes less visionary and more operational. It’s basically saying: here is what this system must be like to survive inside our reality—updates, collaboration, retrieval, real workflows.

Even if a reader doesn’t understand the technology, they can recognize the constraints. This is another subtle writing technique: **anchor the proposal in constraints the organization already respects.**

### **The sixth move: adoption strategy disguised as engineering**

My favorite part is “Accessing Existing Data.”

This is where you can almost see the future ecosystem being designed. Instead of demanding that everyone rebuild their information world from scratch, he makes a bridge. He lowers the cost of participation. He frames the future as renovation, not demolition: old systems can connect to the new one with “some adaptation.”

That’s not only technical design; that’s growth strategy.

### **The ending: a proposal is also a recruitment letter**

Finally, the conclusion makes the real purpose explicit: a practical project, a small scope, a timeline, a resource request. It speaks to managers in the language of controlled risk and high leverage. It speaks to engineers in the language of technical play and pride (the wink about trying object-oriented programming techniques is basically a nerd-bait invitation). Using several layers of languages to different groups is a smart move here.  

> (... and yes, this would provide an excellent project with which to try our new object oriented programming techniques!)
> 

And throughout, he keeps repeating the reassurance lines that act like psychological guardrails:

- not a huge system
- not replacing everything
- not expensive
- not waiting for consensus

In the end, this isn’t just a document that became historical because the web succeeded. It’s a piece of writing that *helped make success possible*, because it invited other people into a small, adoptable experiment—and made saying yes feel safe.

________________________________________________________________

I highly recommend reading the original article that fundamentally shaped how our world still looks today. Whether you're drafting a spec, recruiting for an early project, or building alliances, this is a writing template worth studying. And if none of that applies to you, read it anyway—for the pure intellectual pleasure.

I might share my findings on some classic articles later from time to time. Feel free to subscribe for … random updates.  :) 

### **Reference**:

https://repository.cern/records/6kxvc-v6203?preview_file=dd-89-001.pdf

https://home.cern/science/computing/birth-web/short-history-web
