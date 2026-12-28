# F Goal: Exhaustive and Optimization Modes, Differential Testing, Carry-over and Navigation Certification

**Status.** Written on 27 December 2026, at the designer's direction, to preserve his articulation from his prompt of 14:02 onward (Chicago time). It is the session's compilation, offered for his correction. Part A is his statements, taken closely from the text of his three messages (14:02, 14:46, 14:56), lightly cleaned. Part B is the session's articulation and reading. It changes no other file and does not touch the hard core (`boundary_board_states.md` §14 items 7 to 11). No navigation certification object is specified or built.

**How to read it.** `[obstruction n]` is the exit obstruction file, `[off-host n]` the off-host file, and `[skeleton n]` the skeleton approach file. "The session" is the AI session that compiled this file. "The designer" is the owner of the program.

---

# Part A. The designer's statements

## 1. The modes, the differentials and carry-over (14:02)

### 1.1 Pawn ISBs

Pawn storage ISBs are not easy to measure against Syzygy, because the composition of all viable placements of the pawns with the piece combination composes multiple ISBs into one.

### 1.2 Exhaustive mode

Exhaustive mode is by definition the hard solution. It would include not only the global choice region but also the enumeration of the exhaustive landscape between the global choice region and the entire downstream ISBs. This is by definition infeasible considering the cost model. The idea of exhaustive mode, as he holds it, is to form an understanding of a formalized proof object for a hard solution of chess from the Syzygy basis of exhaustive coverage.

### 1.3 Optimization mode

Optimization mode is where the goal shifts, and with it the cost model calculations and the understanding of what can fit into the cost model's allowance to extend reach and the frontier of the solution. Any exhaustive mode attributes that are off-loaded are understood to be freed for the cost model.

### 1.4 Savings are measured against exhaustive mode

Any savings in optimization mode are measurable savings against a hypothetical exhaustive mode requirement. This is implicit and subtle, and extremely important for understanding the viability of frontier extension relative to Syzygy and exhaustive mode.

- Optimization mode has an understanding of exit obstructions, which allows the possibility of offloading burden on the cost model.
- There are savings the program presents that can be applied to exhaustive mode, and savings unique to optimization mode.
- The savings unique to optimization mode that can be reached can then be compared to what exhaustive mode would require: having that storage and not offloading any burden.
- The classification of forced against choice is a potential storage saving: cost is offloaded from storage, and speed decreases through the cost of classifying a board state within a given ISB.
- There is the idea of removing information from storage, and also of keeping the stored form optimal relative to the exhaustive storage schematic.

### 1.5 The differential

There is an explicit differential between exhaustive mode and optimization mode that can be measured. At this stage, exhaustive mode can be thought of as a prior for differential testing against potential improvements of a composition of integrated specifications.

- **The moving differential.** If optimization mode improves on the frontier of exhaustive mode, that integrated specification composition can be the new differential to measure against. The systematic cost model differential the methodology uses to improve is based on the best priors formed.
- **The fixed differential.** One can always also test relative to the reach of exhaustive mode, to show in the end how far optimization mode progressed beyond it.

### 1.6 The cost of rebuilding a prior

The best priors formed may require rebuilding from zero knowledge, since off-host storage may hold so much information, and so much work may be needed to rebuild it, that progressing from those points gets more and more costly, given the generative property of the solutions that reach the savings.

### 1.7 The loop

There is a general principle at work: differential testing of integrated specification compositions against the cost model, together with the understanding of extending the frontier of the solution. That is how the loop progresses.

### 1.8 Carry-over of certified savings

There is the stored form that proves savings without the optimization mode's exit obstruction logic pruning the burden. An example is the KRvKR idea: no optimal forced sequence to an exit means the board state is drawn under optimality. A saving that is proven and certified can be carried over into every optimization mode attempt from the start. The certification does not need to be derived again, but carrying it over requires that information be carried over.

If the way storage is compressed for the cost model can be formalized systematically as optimization mode progresses, and that information kept for future attempts without an initial storage burden so large that it limits the ceiling of the program's progress, that is a big deal.

### 1.9 Closure work and the information it requires

Closing one exit may prove little in its effect on the cost model, but it is still work that impacts certification. It is work done on the closure of the ISB, and it must be done to certify the property. Upstream understanding is required for closure, and the size of the certification is linked with potential upstream discovery. There is an already set, unchangeable amount of information required to scope the certification space that certifies the property. The question is whether the information in that scope can fit the allowance through iterative progression of optimization mode.

## 2. The navigation certification object (14:46)

### 2.1 Where it enters

There is the off-host storage configuration of machine specifications, and there is a routing through the progression of optimization mode from zero knowledge, which guides optimization mode through the progression of the program from previous attempts.

The KRvKR classification of board states as choice or forced does not exactly require rederivation from zero knowledge. It is compressed enough to have as initial understanding of optimization mode. The information it adds to the burden is so small, and it saves so much relative to keeping the entire priors of these ISBs, that it can just be carried forward.

From this basis one can understand the routing the program takes to get to the point where optimization mode left off. The navigation of the program toward the solution it is systematically trying to arrive at is its own object, which can be carried over. In the off-host storage configuration, a machine can be composed into the machine specifications whose sole role is to inform the ledger of what it must do, from the initial start position, to navigate through the program to the point of progression that the navigation object routes to.

He has had this resolved mentally, as a principle that can be deployed onto optimization mode. It can be described agnostically, and entirely with an example that has nothing to do with chess.

### 2.2 The example, verbose form

A navigation certification object for him to get out of bed and reach the bathroom. It can be given to one who knows nothing about the problem space, and it informs them about the problem space within a systematic understanding of the methodology.

> The bathroom is 3 segmented rooms away from this room. Get up from the workstation, on its left side. Facing left, turn right and take 2 to 3 steps in the direction adjacent to the door until past the obstruction of the workstation. After those steps, turn right and proceed to the exit of the room. Take the required steps to leave the segmented space of the workstation room. You are then at the entrance of the next segment, reachable from the workstation room, facing the appropriate direction. Proceed forward until you reach the front door of the residence. Facing the front door, the bathroom is to the right: turn right. You now face the bathroom door with distance between you and it. Navigate 3 to 4 steps to the door, open it, and pass through the exit of this segment into the new segment, the bathroom. From this position the toilet is front right, a sink is immediately in front, the shower is to the left, and immediately to the right is space to navigate to the toilet. Turn right and take about 1.5 steps, to face the wall. The toilet is then on your left. Turn left to face it and engage with it.

This certifies how to navigate from the anchoring point, the workstation, to the goal destination, the toilet. Take an agent in control of its body, placed in the environment with zero priors, given the object and understanding the steps as measures of distance. He is certain that with nothing but the object it could survey the environment, informed and guided by it, and would reach the toilet at a cost less than with zero knowledge and no object. The verbose object carries a fairly large burden of information.

### 2.3 The example, compressed form

The exits and entrances can instead be treated as objects to reach: **A**, the workstation room and main room exit/entrance. **B**, the front door and main room exit/entrance. **C**, the main room and bathroom exit/entrance.

> From the workstation, navigate optimally to A and proceed into the main room. From the main room navigate to B; do not proceed past B, but arrive at B. From B navigate to C and proceed through C. From the C entrance, the toilet is reached by taking 1.5 steps to the right and turning left to face it.

The first object can be seen as a more exhaustive mode understanding: explicit about how to navigate between the segmented regions, precise, and informative at every position where ambiguity can arise. The second deliberately leaves an open front for navigating the gaps. The gaps are understood by the one providing the object, and their scoping must also be understood in the context of the agent navigating the program. It compresses more and provides regenerative open-front gaps between the denoted exit/entrances.

An agent can then survey the routing between each iterative step to discover the most optimal route from workstation to A, A to B, B to C, and C to the toilet.

### 2.4 The TAS basis

This is a principled understanding of a concept he already held, coming from TAS (tool-assisted speedrunning). Take a video game with deterministic results after every action on any frame, from start to finish. A TAS is literally a navigation certification object that can be deployed into the program's environment as an executable, to navigate the problem space to the certification point, where the time savings the TAS represents emerge.

So the carry-over problem is intuitive in the context of how it is presented and how it has been resolved elsewhere. In a video game there is usually a finite set of inputs possible on a frame. Each frame is a segmented region that can take a combination of inputs. The inputs are deployed at each frame from the initial anchoring position, through each segmented position, until the terminal event being derived.

He understood this to be usually done through brute force exhaustive coverage of the problem space, progressing front to back and taking the trajectory that achieves the outcome in a proven least number of segmented regions for inputs, giving a proven optimal trajectory from anchoring point to end of game (revisited in 3.3). One can tell when a game like this does something sub-optimal through measurements of progression and a cost model understanding of the navigation between checkpoints. For example, going from the start to a next segment that does not depend on the previous one, there may be a window of frames in which to "catch a bus" to the next level or screen, where the TAS can then start from a fresh basis.

### 2.5 In the program

In essence it would be like working back to front, in the program's context of a weak solution of chess: choosing where to start, to progress optimally to the progression point one left off at. The object can be compared to a potentially better one, and the cost model differential measured to see which places the least burden on the cost model. The concern is minimizing the cost of the navigation certification object in arriving at the progression of the program to its optimal form.

The object can be deleted from the off-host storage burden as it is progressed through. It can always exist with its burden cost entirely disjoint from the cost model that burdens the program's calculations. So it is possible for the object not to burden the program at all.

### 2.6 What is understood and what is open

This is quite literally not an open problem. It is understood. What is open is the format or form the object takes to best serve the savings it provides.

- There exists a navigation certification object that compresses optimally. It is clear that the optimal understanding of it exists. The systematic derivation of that optimal object for the cost model is not entirely clear.
- It is unclear whether the object can be compressed in a way that yields savings that extend the frontier.
- It is unclear whether there is a way to reach a certification that yields storage savings that extend the frontier.

The understanding has some formal basis, at least in TAS, which he knows exists. It resolves the open front of the carry-over problem by scoping it properly, as something already known how to address, with the open front being compression of the certification object to its most optimal form. It helps with reproducibility and cost model measurement, and with navigating and exploring integrated specification compositions in the search for savings that allow the frontier to expand. It is a way to arrive back at a point where progression can be attempted, without recalculating from zero priors a position one knows can be reached but that would take forever to reach again unguided.

## 3. The form, the segments, and route dependence (14:56)

1. **The forms are not two.** Verbose and waypoint forms are not the only ways. This is the open front. There are potentially infinite ways to achieve it, to be thought of in terms of NP classification. Treating them as two is a potential pitfall in methodological understanding.
2. **Optimal schedule.** The problem is to be understood with the classification of the derivation of its problem space and its difficulty.
3. **TAS, revised.** If TAS routes are not exhaustively proven optimal, that shows the methodology he is using can be more optimal than formalized TAS methods.
4. **Segments.** The space may be so combinatorially explosive that exhaustive certification is not feasible. But within the scope of a segment, such as between transitions where the next segment does not depend on the previous one and optimality is not carried forward from that exit into the new one, there is a scope where brute forcing can be done exhaustively and certified within that segment. Once that segment is resolved and proven optimal for that scope, move on to the next. Combining the optimal segments yields the optimally played game, and the exhaustive scope is mitigated by segmenting the game in this way. There are tricks that can be deployed, but the principle remains the same.
5. **What the saving is and is not.** It does not make the information required to certify an exit obstruction any more or less of a burden. It is a saving on regeneration to the point of progress from the start of the program, where one has the option of having zero priors to get back to that state, or of using the navigation certification object to reproduce the progression reliably.
6. **What it allows.** Cost model calculations between the two, and a survey of the program's approach to see whether the reach is route dependent.
7. **Routes can combine.** Routing to one point of progression may certify exits for an ISB but not fully, while another approach shows certification which, combined with the first, resolves it. Work can be done on the problem space to fit the storage allowance, then work done on the other certifications that need resolving, where the composition of both forms the certification to certify and progress.

---

# Part B. The session's articulation (for correction)

## 4. How the pieces connect

Exhaustive mode is the fixed reference (1.2, 1.5). Optimization mode chooses what not to carry (1.3, 1.4). The best composition so far becomes the working differential (1.5). Holding its results costs storage, and rebuilding them costs work that grows along the route (1.6). That is what raises carry-over (1.8) and leads to the route as an object with its own form and cost (sections 2 and 3). In his statement (2.6) this scopes the carry-over problem, with the open front being the object's optimal compressed form and its derivation.

The off-host file already holds that the route to a state does not change, and reads it as a recordable object that the ledger would keep [off-host 7, 14, reading 5]. [obstruction 25] requires certifications to be held in a retractable form. What the statements above add is the route's open space of forms, its own cost, and the use of several routes toward one certification.

## 5. Comparisons

**Pawn ISBs (1.1).** One Syzygy table covers many of the program's ISBs, since each pawn placement is its own ISB. A fair storage comparison sets the sum over the ISBs a table covers against that table.

**The exhaustive figure (1.4).** The exhaustive requirement can be stated as an uncompressed information figure [skeleton, designer statements 16 to 18]. The best stored bytes are known only where the stored form has been built.

**Following a route (3.5).**

| | Regenerate from zero priors | Follow a navigation certification object |
|---|---|---|
| Finding what to do and in what order | Paid again | Removed, as far as the object records it |
| Computing each step | Paid | Still paid, unless the result is kept |
| Storage | None for a route | The object, counted in the off-host sum |
| Time to read and follow | None | Paid |
| Information needed to certify an obstruction | Set by the game | The same |

Each form has to reproduce the progression reliably. A gap is safe only if whatever follows the object can close it, so the size of an object depends also on what the follower already holds.

## 6. Route dependence

What must be certified is set by the game. What can be reached within a storage allowance may depend on the order of work. A survey of routes would record, for each: what it certifies, its peak storage burden, its cost to regenerate, and what its results add to those of other routes. An ISB is closed when the union of sound certifications covers every entrance, whichever routes produced them.

Two conditions the session reads as needed for the union to be sound (its proposal, not his requirement):

- **No circular support.** If A's certification assumes B's result and B's assumes A's, the union proves nothing. Each has to trace back to something certified without the other.
- **Survival.** A's result has to be held compactly, or be regenerable, while B's work is done, and that is a cost wherever it sits.

**Segments (3.4).** Under his condition, segments can be certified separately and composed. Where something does carry across, such as the exact position at an exit, the best exit of one segment may not lead to the best whole, and the certification is made for each carried state.

## 7. Neighboring formal results (candidates, method point 14)

These cover general families of computation graphs. They indicate difficulty and do not classify this program's particular instance.

- Choosing what to keep and what to recompute is studied as pebbling. It is NP-hard across the red-blue variants studied. ([On the Hardness of Red-Blue Pebble Games](https://arxiv.org/pdf/2005.08609))
- With recomputation forbidden, the problem is in NP. With free deletion and recomputation, optimal sequences can grow super-polynomially long and the problem is PSPACE-complete. ([same](https://arxiv.org/pdf/2005.08609), [Partial Computations on the Red-Blue Pebble Game](https://arxiv.org/pdf/2506.10854))
- So a route that allows regeneration may lack NP's property that a best answer is short enough to check quickly. A candidate route can still be run and compared with another without knowing the best one.

**On TAS (3.3).** The session's understanding, from its own knowledge and not checked, is that most TAS routes are the best found and are not proven optimal. That shows a place where certified segments could do better. It does not show that the method does, which would need the segments certified and their independence shown.

## 8. Open items

1. The forms of the navigation certification object, and how they are derived. Whether a general principle gives them from the structure of the problem space.
2. Whether such a form yields savings that extend the frontier.
3. A systematic form for carrying certified savings without an initial burden that lowers the ceiling.
4. How much the program's reach depends on the route, and how routes are surveyed.
5. How partial certifications from different routes are represented so they can be combined.
6. Whether the information a certification requires can fit the allowance. Nothing here settles it.
