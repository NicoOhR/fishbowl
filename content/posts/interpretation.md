---
title: "On Some Philosophy of Interpretability"
date: 2026-09-30
banner: "images/UnderweysungderMessung.png"
bannerLink: "https://commons.wikimedia.org/wiki/File:Duerer_Underweysung_der_Messung_181.jpg"
---

With increasing frequency I have been talking to friends and family of various
technical capacities about AI. There is a lot to the conversation about the uber
intelligence that is to come, and I really have no standing to tell you about
what it can and cannot do, what it will do, and what its greater implications
towards humanity are. One specific niche to this conversation that I have staked
out a little watchpost in has been interpretability research. This article
partially expresses why I find this subject so interesting, and more
importantly, it should clarify what the claim "we don't understand how AI works"
actually means. On its face the claim is a technical one: we don't understand
how it works now, in the same way we did not understand the composition of an
atom or we did not understand magnetism. In actuality, because AI is an
object constructed by humans from end to end, the claim underlying "we don't
understand how AI works" is an epistemological question: why is it that even
with complete access, we comprehend so little of it? When claimed, the statement
slides between the technical ("we do not understand, but we will") and the
epistemological ("this is not the kind of understanding that is completable").
I make the case that there is in fact a real limit of what we can understand
about AI, that mathematics has been in this scenario before, and that current
interpretability research already works as though it knows this. To argue this,
we first must develop the ideas of Leibniz, Kant, and Hegel, only on the most
perfunctory levels to allow us to use their ideas to our means. As a secondary
objective, I hope to draw out my personal mind map of how we got to this very
particular moment in research and science.

To be clear, I am not an interpretability researcher, philosopher or
mathematician; I've just read the arXiv articles. I have tried to make this
article accessible to the philosopher who does not know math, the mathematician
who does not know how to program, and the programmer who does not read
philosophy, or any combination of the above. As such, some of the ideas
presented below are caricatures. For the interested reader, I have maintained
a mostly complete annotated bibliography which includes both the sources
directly involved as well as writings whose ideas did not quite make the cut,
but which influenced my thinking nonetheless.


## A Pedigree

Gottfried Wilhelm Leibniz, of calculus fame, worked and derived before the
separation proper of philosophy from the rest of the natural sciences. His
results, in any one of the many fields he wrote on and especially in
mathematics, are underscored by a fundamental belief that through a process of
reason all can become fully known. The primary takeaway we stop here to write
down is the "principle of sufficient reason", which states that nothing is
without reason, and as such everything is in principle intelligible. "In
principle intelligible" does not mean to Leibniz "intelligible *to us* on
a finite horizon". He means that all truths can be arrived at through analysis,
with some truths available only to an intelligence capable of infinite analysis.
The language this analysis would take place in was dubbed the characteristica
universalis. His correspondent Christian Wolff would popularize a version of
Leibniz's philosophy, and eventually lent his name to one half of the explicitly
named "Leibnizian-Wolffian philosophy", a label coined against his will.
Roughly, this is the beginning of German rationalism, which was dominant in
German academia until Immanuel Kant's *Critique of Pure Reason*.

We extract from Kant the upper bounds he places on what reason alone can know.
For Kant, reason can know the appearances of things, but never the
thing-in-itself. As such, instead of our cognition conforming to objects in
reality, objects conform to our cognition, a realization Kant named
a "Copernican Turn" !!!For Nicholas Copernicus, of course, who formulated the
heliocentric model of the solar system!!!. What we can perceive and what is is
the distinction is the distinction between "phenomena", which are things as they
appear to us in space and time, and "noumena", which are things as they are in
themselves apart from our faculties. We can think about noumena, but we cannot
know noumena. This is a hard line which we may never cross. We cannot interact
with our lives as a raw stream stream of data but rather process it through the
forms of intuition (space and time) and the concepts of the understanding
(causality, among others). What we get back after interpreting reality through
these is appearance, that is to say that reality is partially our own
prescription. He does not argue that we should abandon the ambitions of science
like a systematized understanding of nature, but that we must understand that
this system is not something that can be manifested and held in hand with
finality. 

Some years later Georg Wilhelm Friedrich Hegel publishes a lot of famously
uninterpretable texts in large part responding to Kant. We pause to extract from
him the immanent method, and vulgarize the method slightly. The immanent method
is the process of evaluating an object (a text, a rhetorical position,
a society, a people, etc.) on its own terms, by its own definitions, and finding
contradictions within it. For Hegel, the contradiction is productive. Through
contradiction the object undergoes *Aufhebung*. The verb *aufheben* is one of
those fun self-contradictory German words which means to
abolish/preserve/overcome/lift up, English translators settled on "sublate".
Many words have been written on it. The immanent method points towards an
"Absolute", which he referred to as the result together with it's becoming. The
Absolute is not so much a point in time where the dialectics end as it is
a comprehension of the whole. How the absolute interacts history is contentious
and still an open question to some extent. For our purposes however, there is no
completeness to emperical sciences.

Although presented chronologically, no approach entirely deprecates the last,
and depending on who you are talking to, maybe not at all.

## A Disappointment

Having presented a condensed and grossly simplified interval of a strain of
Western philosophy, I will present a similarly narrow history of mathematical
thought. A full if compressed treatment of the history of epistemological crises
in mathematics is a project I've been slowly forming for some time now,
so consider this a sneak peek. As briefly mentioned, Leibniz himself was
a mathematician, and is debatably remembered best for his work on early integral
and differential calculus. His formalism and notations are still mostly the ones
used in the modern day. We will not be discussing whether it was Sir Isaac
Newton or Leibniz who was the first to discover calculus such as it was at the
time, though as far as mathematical spats are concerned I think this is one of
the more interesting disputes. Leibniz himself did not view his calculus as
separate from his philosophical theory. Leibniz's dream, and that of
mathematicians for generations after him, was of a language which carries out
reasoning through symbolic manipulation automatically. *Calculemus*, let us
calculate, so that we may resolve all disputes, he declared. His calculus was
based on the concept of the infinitesimal, which at the time was not yet fully
rigorous. Leibniz himself referred to infinitesimals as "useful fictions".
Eventually, the $\varepsilon$-$\delta$ process operationalized a very similar
looking idea which displaced the infinitesimal as the basis of analysis. Even
so, Leibniz's "useful fictions" were nonfictionally successful. Even though we
could not say exactly what an infinitesimal was, calculus worked, we had bridges
and kinematics to show for it.

Mathematicians pressed onwards in search of a universal calculus wherein we
might describe all things. At the beginning of the 20th century, a series of
truly quite tragic internal inconsistencies in the foundations arose, most
famously Russell's paradox, which questioned the legitimacy of the foundations
of mathematics. Around this time, David Hilbert proposed that all existing
mathematical theories be grounded in a set of axioms which could be proven to be
consistent through a finite procedure, a project which would become known as
"Hilbert's Program". In 1931, Kurt Gödel published his now famous incompleteness
theorems, which showed that no such set of axioms could be both consistent and
complete: a theory strong enough to express arithmetic cannot prove (or
disprove) every statement that can be stated in its own terms, and cannot prove
that it is itself not self-contradictory. On a basic level this result made
clear a Leibnizian Disappointment, there was no calculus with which all things
could be described, at least not one whose statements a finite procedure could
check. The mechanical route to all truth, as it were, was not achievable.

Still, mathematics persisted. The mathematicians did not throw up their hands
and proclaim that no truth could ever be asserted. After all, the
accomplishments of the last centuries remained standing. Even before Gödel's
results, naive set theory evolved into Zermelo-Fraenkel set theory in response
to Russell's paradox, sublating the inconsistencies of the set of all sets not
containing themselves into its axioms. What changed was not the process of
mathematics but perhaps its esprit de corps. The process of mathematics, of
making choices, exploring their consequences, and revising them again, did not
change, but the expectation that one day we would find a perfect set of choices,
one so natural and clear that it would hardly even constitute a choice, stopped
being the organizing goal of the field. With this new understanding, a research
program can be evaluated intrinsically. The contradictions within it arise and
are eventually sublated back into it. In modern mathematics, we admit
alternative foundations to build on, such as category theory and HoTT. Plurality
is now far from a crisis.

This narrative of mathematics began with a Leibnizian ideal. Gödel presented
a Kantian crisis to this ideal, wherein reason (an axiom system) working with
its own tools draws its own limits. The process of mathematics does not change
but becomes more explicitly Hegelian: contradictions from within a mathematical
project lead to revisions and sublation.!!!For a more extensive source on the
philosophy of mathematics, I recommend [Proofs and
Refutations](https://www.cambridge.org/core/books/proofs-and-refutations/A11138AE31DB52797A6E4C3F1856E1CB) by
Imre Lakatos.!!! If I could ask you to take away only one thing from this
section, both for the purposes of this article but also as a generally important
concept in mathematics, it's that while theorem proving is important and
accounts for a great deal of the work that mathematicians do (or at this rate,
did) it's still only one part of the process. Choosing problems and the
definitions which describe them is what prompts understanding.!!!As the great
Bernhard Riemann put it: "If only I had the theorems! Then I should find the
proofs easily enough"!!! 


## A Renewal

In computer science land the narrative progresses in a similar fashion and
around the same time scale. Leibniz is often considered an early!!!sometimes,
the earliest!!! computer scientist. He contributed a lot to early literature on
the binary number system and possessed a well-documented passion for
calculators. As with anything else involving Leibniz, this was part of the
larger philosophical project. Along with the dream of a universal logical
language we discussed earlier, the characteristica universalis, Leibniz wrote on
the calculus ratiocinator, a framework for calculation of that logical language.
Norbert Wiener, "your favorite technologist's favorite technologist", suggested
that Leibniz be considered the patron saint of cybernetics in his 1948
necronomicon "Cybernetics: Or Control and Communication in the Animal and the
Machine". Direct technical influence is sometimes difficult to establish
reasonably, but at least on the level of self-image, Leibniz is a central figure
of the early thinking machine.

About a century later, Babbage designed but never quite finished constructing
what could be recognized as the first digital calculator, the difference
engine!!!This title might be more correctly given to Napier's bones, though I am
sure you'll forgive this trespass!!!. He and the Lady Augusta Ada King, Countess
of Lovelace, would go on to write the first computer programs for the analytical
engine, the successor to the difference engine which was also never constructed
but fully designed. Lovelace herself enthusiastically took to the study of the
analytical engine, translating Babbage's only lecture on the subject into
English from a French attendee's notes, and appending to it her own notes which
were about three times as long. In the first of her notes she says:

> It may be desirable to explain, that by the word operation, we mean any
> process which alters the mutual relation of two or more things, be this
> relation of what kind it may. This is the most general definition, and would
> include all subjects in the universe. […] But the science of operations, as
> derived from mathematics more especially, is a science of itself, and has its
> own abstract truth and value; just as logic has its own peculiar truth and
> value, independently of the subjects to which we may apply its reasonings and
> processes.

Indeed, Lovelace dreamed Leibniz's dream. Eventually, Lovelace and Leibniz
hoped, a science of operations which encodes all things independent of domain
would emerge; this is the calculus ratiocinator. She states the other part of
Leibniz we concern ourselves with, legibility (the ability to understand things
in principle), in the last of the notes: !!!This quote specifically was responded
to in Alan Turing's [Computing Machinery and
Intelligence](https://courses.cs.umbc.edu/471/papers/turing.pdf), which is
a fascinating piece of very very early thinking-machine philosophy. His response
to Lovelace's "objection" here is that machines surprise him all the time: her
claim rests on the fallacy that once a fact is presented, all consequences
appear in the mind at once. However, the computer allows us to explore the
consequences of facts mechanistically. Is this "working out of consequences from
data and general principles" not a sort of intelligence?!!!

> The Analytical Engine has no pretensions whatever to originate any thing. It
> can do whatever we know how to order it to perform. It can follow analysis;
> but it has no power of anticipating any analytical relations or truths.

This is the principle of sufficient reason, applied in a limited sense to the
computer: all things the computer does follow the instructions set to it, and as
such the analysis is, in principle, understood.

We go on in this manner for another century and in that time calculators and
computers which are both designed *and* constructed come about. One of the
greats of that time was one Alan Turing, who likely requires no introduction.
Turing presented a very similar result to Gödel for computability called the
Halting Problem.!!!With a few nuances, Turing's problem and its generalization
Rice's theorem present a basically equivalent "diagonal argument" to Gödel's
first incompleteness theorem. I recommend, along with the rest of the blog,
[Scott Aaronson's post on the matter](https://scottaaronson.blog/?p=710)!!! For
those unfamiliar, or as a quick refresher:

- An algorithm is a well-defined set of instructions, which operates on some
input.
- An algorithm either ends on its own, or never halts.
- For any particular program: Given a description of a program and an input,
does the program eventually halt?
- The question Turing asked: Does there exist an algorithm which can decide if
any program-input pair will terminate?

As it turns out, for programs written for a machine of equivalent computational
power to a Turing machine, there does not exist an algorithm which will always
give you a yes or a no to Turing's halting problem. !!!Technically, Turing's
1936 paper "On Computable Numbers" never refers to halting. For a full and
rigorous timeline of how the problem came to be, I recommend this [short paper
on the subject][halting]!!! As mentioned, Turing's publication is similar to
Gödel's Kantian results. Here, the machine, working with its own tools,
demonstrates the limit of what it can compute. At this point in our story we
should expect that, following from our retelling of mathematics, the process of
programming would not change so dramatically, but the self-understanding of the
practice would adapt to fit the newly found limitations of programming. What
happened was the exact opposite: while the process of computer science and
programming would evolve dramatically, the Leibnizian self-understanding of its
practitioners would remain constant.

Consider the tradition of Charles Anthony Richard Hoare, or just Tony Hoare, for
those of us who can implement QuickSort from memory. It's difficult to overstate
how important Hoare was to computer science. Hoare's contributions spanned
algorithm design, programming language theory, and most importantly for us
(though notably, less important to the field) formal verification. In the paper
that established formal verification as a possible goal for the field, "An
Axiomatic Basis for Computer Programming" (1969), Hoare begins:

> Computer programming is an exact science in that all the properties of
> a program and all the consequences of executing it in any given environment
> can, in principle, be found out from the text of the program itself by means
> of purely deductive reasoning.

Turing had already demonstrated that this is not the case in general. What are
we to make of Hoare's statement then? What Hoare is stating is an aspiration,
a sort of justification for his methodology. Later, in his 1980 ACM Turing Award
lecture, he makes the pithy and now widely quoted remark:

> I conclude that there are two ways of constructing a software design: One way
> is to make it so simple that there are obviously no deficiencies and the other
> way is to make it so complicated that there are no obvious deficiencies.

That is to say, so long as we restrict ourselves to a particular class of
programs, we should be able to deduce what a program does and what properties it
possesses. This is a fair stipulation: ultimately, programs serve a
human-designated purpose by design in a way that mathematical objects do not
always. The nature of the work that programmers engage in essentially allows
them to maintain a basically Leibnizian self-identity, and for most computer
programs, this is not an incorrect approach. Note, *most* computer programs.

## A Digression

I mentioned Norbert Wiener earlier as a founding member of cybernetics. Norbert
Wiener's ideas on how the thinking machine could emerge came from wartime
anti-aircraft prediction, reasoning that a sort of intelligence came from
a system which would correct its behavior from its observations, that is,
feedback loops. This view could be traced to the publication of "Behavior,
Purpose and Teleology" in 1943. The neuroscientist Warren McCulloch and logician
Walter Pitts would publish "A Logical Calculus of the Ideas Immanent in Nervous
Activity" that same year. Although not the first description of what could be
considered a neural network, it was the first *recognizable* form of it. It was
also as far as I can tell the first time the neural network was suggested as
a true model of a sort of intelligence. Pitts would then go on to work under
Wiener at MIT, where the ideas of the neural network from McCulloch and Pitts
and the feedback-purpose of Wiener would converge. Then in 1958, Frank
Rosenblatt implemented the first probabilistic perceptron model for image
recognition, which learned from previous iterations. If you are familiar with
machine learning, you can already see sort of primitive versions of deep
learning and reinforcement learning emerge from this genealogy.

The groundwork of cybernetics was developed in the Macy Conferences, which were
held between 1946 and 1953, and were chaired by McCulloch, though by many
accounts, Wiener was the dominant talker in these events. Wiener coined the term
"Cybernetics" from the Greek kybernḗtēs!!!Also the origin of Kubernetes!!!
meaning "helmsman" in the book mentioned earlier "Cybernetics: Or Control and
Communication in the Animal and the Machine" which became a bestseller. It's
largely because of this book that Wiener became the front man of Cybernetics.
But wait, *what exactly even is cybernetics?* It is difficult to relay precisely
what cybernetics was (or is) because it's by definition an intersectional study;
though I think maybe some cyberneticists would object to the "intersectional"
labeling: in their view, the study is a unified theory which should be seen as
the superset rather than the subset. Cybernetics hoped to be a unification of
biology, information theory, probability, psychology, sociology, and
engineering. There's an air of postwar scientific bravado to their ideas and
it's frankly a little reminiscent of the rocket science cults from around the
same time.!!!James C. Scott named this approach "High Modernism" in his
excellent book "Seeing Like a State", I've also heard it called "Cold War
Rationality" which comes from "How Reason Almost Lost its Mind". That said, the
thread of social engineering spans back to pre-war German thinking, namely
Hermann Schmidt, but I don't think I could neatly talk about this in the
least.!!! 

Later John McCarthy, due to what seems to be dissatisfaction with the direction
of the field of Cybernetics, helped organize the "Dartmouth Summer Research
Project on Artificial Intelligence" in 1956. This workshop is often traced as
the genesis of artificial intelligence as a field. Importantly, the name
"Artificial Intelligence" *is not* cybernetics. In the 1988 edition of the
"Annals of the History of Computing", McCarthy would explain that the name was
chosen to specifically distance the workshop from Cybernetics (and
interchangeably, to distance him from Wiener). This idea of AI was similar to
Hoare's vision in a way, and has been retroactively labeled "symbolic AI" or
"Good Ol' Fashioned AI". The cornerstone of this line of thinking was
a rule-based paradigm, where a system could take in input, represent it through
a calculus, symbolically manipulate it, and return an answer. Sound familiar?

Marvin Minsky and Seymour Papert, the former of whom was an organizer of the
Dartmouth summer workshop, published "Perceptrons: An Introduction to
Computational Geometry" in 1969. The book demonstrated some limitations of the
perceptron and is now credited as freezing research on neural networks.  

McCarthy's strain would become the orthodoxy of AI research for the next 15 or
so years until the first AI winter that is dated to the early 1970s, with DARPA
cutting budget allocated to AI research in the US from 1969 to 1974 and the
Lighthill Report from the United Kingdom in 1973, which reported that this
approach was only really suitable for toy problems with no real application to
real problems. Research in this area would continue though, with resurgence and
the promise of "expert systems" which could give an answer in a specific domain
about specific questions with data supplied by a human, but was cut down to size
once again in 1987 when the business community found that the technology
overpromised and underdelivered, and the expert systems were more or less
abandoned. It is perhaps here that AI, separate from computer science, had its
very own, softer sort of Leibnizian Disappointment. This is not to say that this
line of research produced no results. From this lineage we got Lisp, garbage
collection, SAT solvers, theorem provers, etc. The outputs of symbolic AI were
*sublated* back into CS. To you or me, a rules checker hardly constitutes AI,
but at the time it certainly was.

Finally, and only some 4000 words later, we arrive at the state of the art in
machine learning, with Rosenblatt's stochastic vision realized at last. In 1982,
Paul Werbos applied a known algorithm for automatic differentiation to
multilayered perceptrons (MLPs), allowing for a more general learning procedure.
At around 2012, hardware advanced enough to accommodate the computational
intractability that AI researchers faced in the past.!!!It could be argued that
the success of deep learning can in some part be attributed to how accidentally
accommodating the GPU architecture was to the deep learning workload. In this
way it's possible that the current cutting edge of AI just sort of stumbled into
an architecture that works well on the machines that we have, and that there are
better method/hardware datums. I'm personally skeptical of that, but then again
I'm not getting [$75 million of funding now am
I](https://finance.yahoo.com/technology/ai/articles/extropic-signs-75-million-letter-163200858.html)!!!
Coupled with the proliferation of the internet, data could be accessed and
processed at a much grander scale than before. It was at this point that machine
learning techniques could be applied for real use cases and on a wider scale
than the one-offs and toy problems that they were relegated to before. However,
this is in tension with Hoare's and McCarthy's approach.

## An Interpretation

Neural networks are programs which induce behaviors no one wrote out explicitly.
Hoare was able to verify a program against what it was meant to do, contingent
on being able to say what it was supposed to do to begin with. Now, programs are
able to answer questions where it is difficult to say what "as intended" even
means!!!Relevant [XKCD](https://xkcd.com/1425/)!!!. There's a Faustian bargain
to using a neural network: one receives a powerful daemon capable of answering
very general and difficult questions to embed into their machine, but trades the
ability to explain why the machine gives the answer it does. To continue this
tenuous metaphor, interpretability is the dissection of this daemon.

Due to recency, the history of interpretability is much more magmatic, and
should likely be relegated into its own piece entirely. "Mechanistic
interpretability" was coined by Chris Olah, then at OpenAI but now a co-founder
of Anthropic, in a footnote to "Zoom In: An Introduction to Circuits", which was
published in 2020 in Distill. To explain what the field and term mean, we draw
on Naomi Saphra and Sarah Wiegreffe's 2024 paper "Mechanistic?": in its most
general, mechanistic interpretability can be understood as the body of research
around internal mechanisms of AI architectures. To be more specific about the
technical meaning of the research, mechanistic interpretability stresses the
study of causal mechanisms in a model, how functions inside the model transform
some causes into some effects, and importantly, *why* they transform cause to
effect in that manner.
[According](https://x.com/ch402/status/1817722410843644069) to Olah, he
introduced the term to distance his research from earlier attempts at
interpretability in computer vision!!!Specifically, saliency maps, which turned
out to be less useful than anticipated!!!. 

So what was Olah's and Distill's approach? Cyberneticists sought to understand
their field by very literally claiming that the machines they constructed were
representative of the actual neuroscience; Olah makes a similar connection by
way of metaphor. In the same way that modern biology was born from testable
claims regarding cells and the process of biology, Olah introduces three
testable claims regarding features and the neural network: 

> Three Speculative Claims about Neural Networks 
> * **Claim 1: Features.** Features are the fundamental unit of neural networks.
>   They correspond to directions. These features can be rigorously studied and
>   understood. 
> * **Claim 2: Circuits.** Features are connected by weights, forming circuits.
>   These circuits can also be rigorously studied and understood. 
> * **Claim 3: Universality.** Analogous features and circuits form across
>   models and tasks.

Stripping the technical language from the claims, the first and second claim
introduce the notion that within the pile of linear algebra that makes up the
model, there exist mechanisms (features) which link together (circuits) to
produce the results of the model. The third claim then says that these
mechanisms show up in similar ways across different models/task combinations.
Provided these claims are correct in some sense, we would be able to claim that
we *can* explicitly understand how a neural network comes to its conclusions.

The novel technical components of Olah's and others' work are the tools which
supposedly allow us to test these claims. A full and technical breakdown of the
arguments for these tools can be found in both "Zoom In" and in "The Building
Blocks of Interpretability", though to give you a sense of the methodology,
we'll explore the eye catching feature visualization argument.

> Authors note: I'm skipping this for now, I think a run down and reproduction
> of the feature visualization would be good to give the reader a picture of
> what interpretability is. it should be mentioned that to actually get images
> that are interpretable, there needs to be pretty heavy regularization applied
> to the learning step. OTOH, this might be too long :/

While this is all well and good, and one can plausibly make out a dog's eye or
a curve in the above examples, we might still be skeptical that these tools mean
what Olah argues they mean. At every point in this process, the choices made are
not unique. You end up with an explanation for what a neuron is doing that is
feasible, but which is not canonical in any particular way. This is fine though,
since in Olah's view "features do not need to be flawless detectors for it to be
useful for us to think about them as such". Features and circuits are the
"useful fictions" that infinitesimals were to Leibniz. Olah does not need to
understand the neural network in the same way that Hoare could understand his
program, he only wishes to understand the neural network in so far as it can be
useful to understand it. How much you trust an explanation of neural network
behavior based on circuits and features depends on how well it stands to the
empirical evidence and how useful it is as an explanation. Olah puts it best
that "perhaps circuits could act as a kind of epistemic foundation for
interpretability". The natural sciences could never have the expectation that
the objects they study were legible or understandable inherently in the way CS
did; Olah proposes that ML researchers adopt that same self understanding. The
Leibnizian picture of a program which you understand through capital R Reason
gives way to a program you must understand empirically by testing falsifiable
claims. Olah's position amounts to the technical reading of understanding in AI:
we do not understand AI in the same way we did not understand the cell, and as
we understand the cell now, we will understand AI in the future. However, this
pragmatic approach sits anxiously next to the earlier claim that these mechanics
can be rigorously studied and understood. The article slides between claim 1's
epistemological promise of rigor and the pragmatic science the article ends
with. The method changes towards the empirical while the promise remains tacitly
epistemological. I'm not taking pot shots at a six-year-old paper in a subject
where literature is outdated within the quarter; Olah did not make a mistake so
much as fall into a slide that is the natural result of a field where the
methodology outpaced the vocabulary.

At this point, drawing the parallels between mathematics and computer science to
interpretability, we would expect a Kantian break which forces the field of
interpretability to work in a more Hegelian register. Unlike Gödel's and
Turing's results however, there is no *one* distinct and dramatic theorem which
shakes up the field. This is again likely due to the magmatic quality of the
history of interpretability. Beginning with "Toy Models of Superposition",
published by Anthropic, a series of smaller, softer kinds of breaks emerges.

Olah's claim that features can be rigorously understood is complicated by the
fact that certain neurons feature *polysemantic* behavior, that is, some
neurons' activations possess *multiple meanings*. A famous and somewhat
contentious example of this is the car-cat neuron, which Olah brought up in
"Zoom In", in a computer vision model which responds to both cars
and cats. This alone is not necessarily problematic, since even if one neuron
has multiple meanings, we can still plausibly discern those meanings and
understand them. 

> Authors note: just a picture of the cat car feature visualization here

Much more philosophically problematic is how such polysemanticity
(theoretically) emerges: superposition. The concept of superposition, which is
outlined and investigated in smaller models in "Toy Models of
Superposition", proposes that dense networks, where every individual neuron
in one layer connects to every other neuron in the next, are approximations of
a much larger sparse network where each neuron represents a single, rarely
active feature. The sparse network is more intuitively interpretable, since each output
can be traced back to a particular circuit through the network, how a network
computes an output is readily understandable. When the sparse network is
compressed into the dense network, this intuition is lost but we get a much more
computationally feasible network. In this way, the expressive power of a dense
network is from its ability to represent more features than it has
dimensions. If this is true, *features do not live in the neurons*.
Superposition implies that features are just out of reach and need to be
inferred from the model's activations, which are the only things we can actually
have in hand. 

We still *can* approximate these features though. In "Towards Monosemanticity",
Anthropic popularized a tool towards making such an approximation called a sparse
autoencoder, often abbreviated as SAE, and scaled it up in the follow-up
"Scaling Monosemanticity", from which the examples below are drawn. The SAE attempts to decompose the
activations of the network into a sparse combination of features (that is,
a combination where most features do not contribute to the overall
decomposition). An example, slightly fabricated for expediency, to make this
idea concrete is a token "Bridge" in the sentence "The Golden Gate Bridge is
a suspension bridge in San Francisco." The SAE would find a decomposition:

$$ \text{Bridge} \approx  \sum f_i(\text{Bridge})d_i \approx 8.1 \times
\text{[Golden Gate Bridge]} + 2.0 \times \text{[famous landmarks]} +
\dots$$

Each $d_i$ is a learned direction, often human understandable, called a feature
or "dictionary item", and $f_i$ is the activation the SAE's encoder computes; both
are learned through a similar process of machine learning to the model itself. There are millions such features, and $f_i$ is sparse in the sense
that it is $0$ for the vast vast majority of them. Importantly,
many of these features are multilingual, so if the above sentence was translated
into Mandarin, the same $d_i$ would light up. Additionally, when the Golden Gate
Bridge feature was manually turned up, the Golden Gate Bridge
began to leak into everything the model produced, which establishes that, in
some sense, the direction that the SAE learns does meaningfully correspond to
the Golden Gate Bridge in some way. This establishes a causality. While these
invariants are encouraging, the SAE is not invariant to the dictionary size,
which we choose ahead of time. The SAE, being a learned thinking machine in and
of itself, suffers from the same challenge as the language model itself, since
larger dictionaries represent features in increasingly finer resolution. That is to say, while the directions the SAE finds are not
arbitrary, as is demonstrated by turning up the Golden Gate Bridge feature, they
are not *unique*. The SAE inherits the Copernican Turn. Where Kant said that
reality conforms to our cognition, the SAE says that the features conform to the
dictionary.

In this capacity, using SAEs to understand language models serves as
a sublation as well. The "feature" is preserved as a meaningful direction in the
activation space of the network, but was changed to a non-unique approximation,
rather than a true understandable representation. Abolished entirely was using
a single neuron to determine a feature. From the sublation of the SAE several
contradictions come up, such as the feature splitting and dependence on size
mentioned earlier, as well as other tensions, such as "dark matter" which
is activity that the dictionary cannot attach a feature to. Following the
dialectic, the tensions in this method are sublated in the follow up study,
"Circuit Tracing". Here, a much sparser model called the cross-layer transcoder
(CLT) learns to stand in for the model's MLP layers. For intuition's sake,
think of this part as the wiring between fuzzy language concepts. The CLT is
specifically trained to be very sparse, so attribution becomes a matter of
interpreting the connections that light up the most. Then, using the sparser CLT
in place of the MLPs, we can inspect the "local" or per prompt behavior of the
model; this allows us to connect together the computation graph. Whereas the
SAE focuses in on how activations decompose into features, this approach
interprets features by way of their relations to other features and the final
outputs. Some of the limitations of the SAE are preserved, for example, the
results of the CLT are still covariant to its size, in the same way that the
features of the SAE depend on the dictionary size. However, this methodology
abolishes the notion of the feature as an isolated unit and
rather allows us to think of features more appropriately as parts of larger
compositions that start with the input tokens and end with the next output. We
give up the universal dictionary the SAE builds for the local per-prompt
circuits. 

Superposition suggests the existence of a true, massively high dimensional,
sparse network underlying the dense one. The field, instead of chasing after
this true sparse representation, moves towards tools that are far more
practical. Dictionary sizes for SAEs are tuned towards convenience and graph
attributions give up the universal dictionary for the per prompt model. While
the true sparse model might, in some vague sense, exist, it's not what we're
looking for.

Interpretability researchers are often fond of the biology framing, and for good
reason. The object they study is grown (trained) instead of being designed, the
fundamental vision of Wiener's cybernetics is realized in this capacity. In
parallel, not in opposition, to this analogy I argue that the development of the
tools of interpretability follows a similar track to the way objects are studied
in mathematics, where there is a back and forth tension between the object you
are studying and the gauge you study it with. In the way that mathematics
answers questions about abstract objects by continuously creating new metaphors
to see the object and sublating one metaphor into the next, interpretability
attempts to gauge the internals of language models by continuously casting the
weights and activations of the models into human understandable spaces. While
the object a biologist studies may change in name and taxonomy with their
microscope, the object is always just the one thing, and it lives in a petri
dish. On their face, weights and activations are just as reified as the cell only
they live in a GPU instead. But what interpretability actually studies, the
features, circuits, and *meanings* exist only inside human defined
dictionaries. Interpretability finds that the object it studies *changes
fundamentally* depending on the microscope, as in mathematics where choosing
definitions and problems *is* the knowledge, the *representation is all there
is*.

## Conclusion

> Author's Note: Writing out the parallels explicitly and where it breaks. The
> punchline is that, while we might seek to understand interpretability as
> a normal science, it functions and acts much more as a phenomenology. How much
> does the dialectic ever complete is the tricky part. So far, history has not
> ended, and I am prone to say that this dialectic is not something we can
> complete in a satisfactory manner, the best we can do is spiral towards it.
> Importantly, I'm not saying that we'll never be able to use the results of
> interpretability towards a better form of AI, but I also do not think this is
> a completable notion. A TL;DR, maybe.

## Nick's Objection 

> Author's note: Nick's "Neural Networks Are Already Clean" demonstrates
a similar sliding back and forth that Olah does. What he basically argues for is
that we spiral in a dialectical way, Liv Gorton explains some problems with his
post. The point being that when one the main guys is saying "We already
understand neural networks", and in a parenthetical "if what you mean by
understand is this this and this" shows that the work of interpretability is of
sublating previous models into the next and rubbing up against the rough edges
of it's contradictions.


[halting]: https://doi.org/10.1016/j.jlamp.2021.100687

