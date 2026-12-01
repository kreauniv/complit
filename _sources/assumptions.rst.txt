Assumptions and implications
============================

When writing procedure and function definitions to express a problem's
solution, the HtDP documentation requirements help us clarify the meaning of
each procedure/function definition before we even write it. Once we write it,
we might live under the assumption that what we've written is according to what
we documented.

**How do we know that what we wrote meets our intended meaning?**

This is the central question tackled by many different tools provided by
nearly every programming language or system. These tools fall into the following
kinds --

1. **Unit testing libraries** : These typically help check individual examples
   in a variety of contexts including extremities where failures are more likely
   and expected. In Racket, the package ``rackunit`` provides definitions that
   help write such "unit tests". We saw some of these in use in
   :ref:`knowing-it-works` where we checked some expectations of our parsing
   definitions.

2. **Property testing** : This refers to an approach of checking whether
   "properties" of a definition hold, by randomly generating inputs and testing
   the predicates associated with a property. There is some method to this
   "randomness" however, and once a failure occurs, property testing libraries
   also provide a facility known as "shrinking" where the failure case is reduced
   to a simple example that also exhibits the same kind of failure. These are
   therefore very useful **if** (and that's a big **if**) the programmer is adept
   at discovering such properties to be tested.

   Racket has packages quickcheck_ and rackcheck_ that provide definitions to
   help articulate properties of our definitions. After `the QuickCheck paper`_
   was published with an implementation first for Haskell, it was quickly ported
   as a library into many programming languages (See `wikipedia:QuickCheck
   <wikiqc_>`_).

3. **Contracts** : Contracts declared on identifiers help clarify the
   assumptions under which the identifiers can be meaningfully deployed and the
   implications they guarantee when meaningfully deployed. Operationally, they
   are checks inserted for the arguments and results of procedure definitions
   "provided" by modules, which ensure that all the necessary pre-conditions
   for a definition to apply (the assumptions) are met before the definition is
   used, and also that the definition indeed defines what it intends to define
   (the implication). These checks are run for each invocation of the
   definition, much like the way we inserted ``(when <cond> <error>)``
   expressions to check arguments.

   Racket provides definitions that make declaring such contracts_ an integral 
   part of the language. We've seen contracts in the documentation, though we
   haven't used them ourselves yet.

3. **Type systems** : Type systems offload the task of checking some kinds of
   pre-conditions and post-conditions of our definitions to a separate phase
   called the "type check" phase that is run only once when our program is
   compiled. While Racket attaches types to values, but not identifiers,
   type systems do their job by attaching types to identifiers and proving
   that declarations and inferences are consistent.

   Racket has a sister language called `typed racket`_ which lets you declare
   argument and result types of your definitions and get them checked beforehand
   instead of every time a definition is used, like with contracts. Once your
   program passes the type check, it is almost as though your program will be run
   without explicitly checking these while running, thereby making it faster
   than with contracts by doing less work overall.

   Pyret_ uses type declarations much like `typed racket`_ and you'll encounter
   this in your ICT course, so we won't deal with it in this course.

4. **Dependent type systems** : These are kind of "type systems on steroids".
   While many languages have type systems that live in a separate universe from
   the universe of values, dependent type systems bridge the two and let you
   express types that are dependent on other known values. This has been shown
   to be a very powerful tool capable of modelling and proving complex
   mathematical results through what is known as the "Curry-Howard
   correspondence" or the "types are propositions and programs are proofs"
   correspondence. We won't say much more about these in this course, except to
   say that if you're interested in a career in mathematics, then learning
   about these via languages like Lean_, Isabelle_ and Rocq_, and following and
   participating in projects like Mathlib_ would be of great interest and use
   to you. 

   In languages like Lean_, you can express a proof of correctness of your
   program before it even gets to run and when it passes the Lean compiler,
   your program has been proved to be correct according to the encoded
   specification. This means, the problem now shifts to ensuring that the
   specifications are encoded correctly!

We won't be looking at these in detail in this course. However we'll look at
"contracts" a bit closer as it is involved in the documentation you'll be
referencing. Also, when you're working with other languages, you should look
for the equivalent of contracts to understand the behaviour of definitions
you're borrowing from a library. Furthermore, type systems are closely related
to contracts in what they help clarify, though operationally they're different.

The **reason** we won't be looking at these in depth is that they all
constitute a set of tools that turn the mechanism of computing on to validating
what we're expressing in programming languages. They do not alter the **meaning**
of the programs we write [#tsmean]_ except to make clear to those making use of
definitions written by others as to the conditions under which those
definitions are usable and the guarantees they provide when used under those
valid conditions.

Contracts
---------

We saw in an earlier section when working with the "image" package from HtDP,
the documentation for ``triangle`` shown in :numref:`fig-triangle-docs`.

.. _fig-triangle-docs:

.. figure:: images/triangle-docs2.png
   :align: center

   The Racket documentation for ``triangle`` from the ``2htdp/image`` package. 

We're now going to dive a little into some of what this documentation tells us.
In particular, pay attention to the following declaration --

.. code:: racket

   side-length: (and/c real? (not/c negative?))

It is not hard to guess what this means. If we read ``negative?`` as a predicate
that tells us whether a particular number is negative or not, then we might
guess that ``(not/c negative?)`` expresses the idea of a "non-negative number".
So the entire expression seems to be saying something like "a real number
that is not negative". This tells us that when using the ``triangle`` definition,
the ``side-length`` argument can be either 0 or any real number greater than 0.

Indeed, if you ``(require 2htdp/image)`` and type the expression shown in
:numref:`fig-triangle-nn` into the interaction window, you'll see an error
message as shown.

.. _fig-triangle-nn:

.. figure:: images/triangle-nn.png
   :align: center

   What happens when passing a negative number for the ``side-length``
   argument of ``triangle``.

Now how do we use "interrogation" to understand the ``(and/c real? (not/c negative?))``
expression?

.. _fig-negative:

.. figure:: images/negative.png
   :align: center

   What ``negative?`` means -- it is just a "predicate" that tells you whether
   its argument is a negative number or not.

From :numref:`fig-negative`, we see that in the usage context where you're
giving a number as an argument, it tells you whether the number is a negative
number or not. You can also see from the last interaction in :numref:`fig-negative`
that it has a contract too -- that its argument **must** be a real number
and not something else.

.. _fig-real:

.. figure:: images/real.png
   :align: center

   ``real?`` is a predicate that checks whether the argument is a real number.

So in order to establish that a given value is a "non-negative real number",
we must combine the idea of a real number as captured by the predicate ``real?``,
as shown in :numref:`fig-real` with the constraint that it is ``(not/c negative?)``.
That is the job of the entire ``(and/c real? (not/c negative?))`` construct,
which you can see can itself be used as a predicate to check a value,
as shown in :numref:`fig-andc`.

.. _fig-andc:

.. figure:: images/andc.png
   :align: center

   The ``(and/c ...)`` expression is a "contract" and contracts can be used as
   predicates to check whether a value meets some criterion.

As you might've guessed by now, the ``/c`` in the names ``and/c`` and ``not/c``
stand for "contract", to distinguish them from the regular boolean operators
``and`` and ``not`` which operate on boolean values and not on predicates.

You can read the introduction of `Racket contracts`_ to get an initial idea of
what constitutes a "contract". In particular, symbols, numbers and strings are
valid as contracts that recognize themselves. Procedures with arity 1 (meaning
procedure that accepts one argument) are treated as "predicates" and are
expected to produce ``#f`` to indicate that the argument does not meet the
contract. This means you can write your own contracts as ordinary procedures.
For example --

.. code:: racket

   (define (one-to-ten? n)
      (and (integer? n) (>= n 1) (<= n 10)))

The above contract can also equivalently be given explicitly like this -

.. code:: racket
   
   (define one-to-ten/c (or/c 1 2 3 4 5 6 7 8 9 10))
   ; or alternatively as any of the following --
   ; (define one-to-ten/c (and/c integer? (>=/c 1) (<=/c 10)))
   ; (define one-to-ten/c (and/c integer? (between/c 1 10)))
   ; (define one-to-ten/c (integer-in 1 10))

Though predicates like ``one-to-ten?`` that we write can now be used to declare
contracts, there is more to making them a full fledged contract, because we
also need to account for what happens when contracts fail and how to produce
error messages that the programmer can understand.

.. note:: For our purpose, the main take away from contracts is that for the
   person reading your code, they help clarify the assumptions under which your
   definition(s) can be used and, when used appropriately, the implications they
   guarantee. It is an added bonus that contracts are live and will check and
   report on these assumptions and guarantees wherever the definitions are
   used. Contracts are therefore a limited but useful way in which your
   program can be interrogated without you explicitly interrogating it.
   If a contract does not fail, all is well. However, when it does, you get
   rich information about what exact assumption or implication was not met.

Writing definitions with contracts
----------------------------------

The most value provided by contracts is when you define your own words. You can
use contracts to communicate to anyone using your definitions what kinds of
arguments to supply and what kind of a value to expect when using the word as
an operator (if you're defining an abstraction, that is).

`Function contracts`_ describes how to define words along with contracts
for their arguments and implied values.

To make definitions with contracts, you use ``define/contract`` instead of
``define``. In Racket, words with the "/" character are often intended to be
read as though "/" stood for "with". So ``define/contract`` is intended to be
read as "define with contract". 

For example, in :ref:`The number guessing game`, we checked an argument of our
procedure like this --

.. code:: racket

   (define (play-number-guessing-game max-number)
      (when (not (and (integer? max-number) (> max-number 1)))
        (error "Expecting a positive integer > 1"))
      ...)

We can define this using contracts like this --

.. code:: racket

   (require racket/contract)

   (define/contract (play-number-guessing-game max-number)
      (-> (and/c integer? (>/c 1)) void?)
      ...)

The ``(-> ...)`` term first mentions contracts for all the arguments in
sequence, and finally the contract met by the result. In this case, there is no
explicit result and so we declare that as meeting the ``void?`` contract.
The ``(>/c 1)`` expression is to be read something like "contractually
greater than 1" and the contract is equivalent to the predicate
``(lambda (n) (> n 1))``.

The reason ``->`` which looks like an "implication arrow" is used to declare
the contract for a function/procedure is because it is in essence saying "if
the assumptions for the arguments hold, then I grant that the implied result
will honour the result contract". It is, of course, up to the body of the
definition to fully conform to the contract laid out. If it fails in some
circumstance, the contract mechanism will call it out with an appropriate error
message.

We will pull aside the veil to look at what these words are and how we could've
constructed these concepts ourselves.

.. _Function contracts: https://docs.racket-lang.org/reference/function-contracts.html
.. _Racket contracts: https://docs.racket-lang.org/reference/contracts.html
.. _Lean: https://lean-lang.org
.. _Isabelle: https://isabelle.in.tum.de
.. _Rocq: https://rocq-prover.org
.. _Mathlib: https://mathlib.org
.. _Pyret: https://pyret.org
.. _typed racket: https://docs.racket-lang.org/ts-guide/
.. _contracts: https://docs.racket-lang.org/reference/contracts.html
.. _the QuickCheck paper: https://dl.acm.org/doi/10.1145/357766.351266
.. _wikiqc: https://en.wikipedia.org/wiki/QuickCheck
.. _quickcheck: https://docs.racket-lang.org/quickcheck/index.html#%28form._%28%28lib._quickcheck%2Fmain..rkt%29._with-small-test-count%29%29
.. _rackcheck: https://docs.racket-lang.org/rackcheck/index.html

.. [#tsmean] Actually in some cases they do, such as with type systems, but
   that's a subtlety we can gloss over given the introductory nature of this
   course.

Understanding contracts through construction
--------------------------------------------

Let's take a function that ought to be familiar by now -- calculating the squared distance
of a 2D point from the origin using Pythagorus' theorem.

.. code:: racket

   (define (distance-2d x y)
      (sqrt (+ (* x x) (* y y))))

Now, it looks like ``distance-2d`` is innocent enough that it doesn't look like an invalid
definition. Nevertheless, we can use it in invalid ways. For example, --

.. code:: racket

   (distance-2d 2+3i 3+2i) ; The concept is meaningless for complex numbers.
   (distance-2d "monkey" "giraffe") ; The concept is even more meaningless for strings.
   (distance-2d 'x 'y) ; ... and just as meaningless with symbols.
   (distance-2d (list 2 3) (list 3 2)) ; ... and lists too.

As you can see, the list of cases where an application of ``distance-2d`` is meaningless
is likely longer than the list of cases in which it is meaningful. It would therefore
be of help to the one who intends to use ``distance-2d`` to be told what are the correct
circumstances for its use.

In this case, we expect both the arguments ``x`` and ``y`` to be real numbers as the concept
of ``distance-2d`` is not defined for any other kinds of arguments. If these conditions are met,
then `distance-2d`` guarantees a positive real number as a result. Let's express these without
using the contract mechanism first.

.. code:: racket

   (define (distance-2d x y)
      (when (not (real? x))
         (error "Expected a real number for x."))
      (when (not (real? y))
         (error "Expected a real number for y."))
      (define result (sqrt (+ (* x x) (* y y))))
      (when (not (real? result))
         (error "Failed to produce a real result."))
      (when (not (>= result 0.0))
         (error "Failed to produce a positive real result."))
      result)

So the first principle we're taking on here is that an abstraction produces an
`error` when used under conditions in which it does not have any meaning.

Now that's quite an eye full to read, but now more faithfully captures the
constraints under which ``distance-2d`` is meaningful.

How can we make this more readable so that this condition is evident by just
looking at the code?

We see a lot of repetition there we can abstract out. For example, the patterns
of checking for a value being a real number are nearly the same. If we set
aside the small differences in the error messages, we can define a new word
to help make that clear --

.. code:: racket

   (define (must-be-real val)
      (when (not (real? val))
         (error "Expected a real value.")))

   (define (must-be-non-negative val)
      (when (not (>= val 0.0))
         (error "Expected a non-negative value.")))

   (define (distance-2d x y)
      (must-be-real x)
      (must-be-real y)
      (define result (sqrt (+ (* x x) (* y y))))
      (must-be-real result)
      (must-be-non-negative result)
      result)

The ``(must-be-real x)`` and such expressions do not clearly contribute to computing the
result of ``distance-2d`` but only serve to gate the actual central computation step
that requires these conditions to be met. Here, ``must-be-real`` will fail if its argument
is not a real number. Otherwise it has no impact. Let's call such a procedure a "guard"
for now.

Now let's perform a "beta abstraction" (a.k.a. :doc:`generalizations`) step on the
``x`` and ``y`` sub-expressions, over the ``(sqrt ...)`` expression. This transforms
``(sqrt (+ (* x x) (* y y)))`` into ``((lambda (xa ya) (sqrt (+ (* xa xa) (* ya ya)))) x y)``
(using ``xa`` and ``ya`` to visually distinguish them from ``x`` and ``y``). This gives us

.. code:: racket

   (define (distance-2d x y)
      (must-be-real x)
      (must-be-real y)
      (define result ((lambda (xa ya) (sqrt (+ (* xa xa) (* ya ya)))) x y))
      (must-be-real result)
      (must-be-non-negative result)
      result)

Now notice that the ``(lambda ...)`` sub-expression is completely independent of the context
introduced by ``distance-2d`` -- that in which the arguments `x` and `y` take on meaning.
We can therefore abstract the whole body of the definition over this `(lambda ...)`
sub-expression.

.. code:: racket

   (define (distance-2d x y)
      ((lambda (calculation)
         (must-be-real x)
         (must-be-real y)
         (define result (calculation x y))
         (must-be-real result)
         (must-be-non-negative result)
         result)
      (lambda (xa ya) (sqrt (+ (* xa xa) (* ya ya))))))


We can now see clearly that ``(lambda (xa ya) (sqrt (+ (* xa xa) (* ya ya))))``
is the core meaning of ``distance-2d`` and the other lambda is defining the
conditions under which this core meaning is valid. Let's call out this
lambda for clarity --

.. code:: racket

   (lambda (calculation)
         (must-be-real x)
         (must-be-real y)
         (define result (calculation x y))
         (must-be-real result)
         (must-be-non-negative result)
         result)

But we now see that this doesn't stand alone and depends on what ``x`` and ``y``
mean. So we can further turn them into argument as well.

.. code:: racket

   (lambda (calculation x y)
      (must-be-real x)
      (must-be-real y)
      (define result (calculation x y))
      (must-be-real result)
      (must-be-non-negative result)
      result)

We also see that the ``(must-be-real result)`` and ``(must-be-non-negative result)``
are both making "assertions" about a single value. Our starting point is the
sub-expression below --

.. code:: racket

   (must-be-real result)
   (must-be-non-negative result)

Abstracting over the common ``result`` gets us --

.. code:: racket

   ((lambda (val)
      (must-be-real val)
      (must-be-non-negative val))
    result)

Now the ``(lambda ...)`` there is independent of ``result``. So let's write down
just the abstract part for clarity --

.. code:: racket

   (lambda (val)
      (must-be-real val)
      (must-be-non-negative val))

The meaning of this abstraction is clear enough that we can name it quite easily --

.. code:: racket

   (define must-be-real-and-positive
      (lambda (val)
         (must-be-real val)
         (must-be-non-negative val)))

If we then abstract over ``must-be-real`` and ``must-be-non-negative``, we get -

.. code:: racket

   (define must-be-real-and-positive
      ((lambda (condition1 condition2)
          (lambda (val)
             (condition1 val)
             (condition2 val)))
       must-be-real
       must-be-non-negative))

Now let's focus on the outer ``(lambda ...)`` expression just like we did with earlier
with the result of our abstraction step -

.. code:: racket

   (lambda (condition1 condition2)
      (lambda (val)
         (condition1 val)
         (condition2 val)))

How do we **read** this? If ``condition1`` and ``condition2`` are "guards", then this 
``lambda`` takes two such guards and produces a combined guard that ensures both
the guards' conditions are met -- i.e. that both ``condition1`` **and** ``condition2`` are met.
And since it is independent of the specific guards and of the specific value, it is a
reusable piece of construction we might call ``and-guard`` (for now), taking our cue from
"``condition1`` **and** ``condition2``".

.. code:: racket

   (define (and-guard guard1 guard2)
      (lambda (val)
         (guard1 val)
         (guard2 val)))

So now we can rewrite our original ``distance-2d`` definition's constraints can be written as --

.. code:: racket

   (lambda (calculation)
      (lambda (x y)
         ; Pre-conditions
         (must-be-real x)
         (must-be-real y)
         ; Calculation
         (define result (calculation x y))
         ; Post-condition
         ((and-guard must-be-real must-be-non-negative) result)
         result))

How do we **read** this construct? Its argument is expected to be a plain (i.e.
unguarded) "calculation" to be performed, and its turns this calculation into a
guarded version which takes the same number of arguments and produces the same
result as the calculation, but adds guards for the arguments and the result
along the way! This is, in essence, a "function contract" and in this case,
this is the contract for the distance calculation.

Racket's contract words
-----------------------

The ``racket/contract`` package provides convenient words to express such a contract of an
abstraction like ``distance-2d``. Using this, the contract for the calculation can be expressed
more easily using ``define/contract`` (to be read as "define with contract") --

.. code:: racket

   (require racket/contract)

   (define (positive? x) (> x 0.0))

   (define/contract (distance-2d x y)
      (-> real? real? (and/c real? positive?))
      (sqrt (+ (* x x) (* y y))))

The ``define/contract`` is pretty much the same as the ordinary ``define``,
except for the first term immediately following the argument declaration.

Here, the term immediately after ``(distance-2d x y)`` describes the contract
of ``distance-2d``. The ``->`` provides one guard condition for each of the arguments
to the abstraction, and the final guard condition describes what the result
of the computation is expected to satisfy.

.. code:: racket

   (-> real? ; Says first argument `x` must be a real number.
             ; This is our `guard1`.
       real? ; Says second argument `y` must be a real number.
             ; This is our `guard2`.
       (and/c real? positive?) ; Says the result must be both real and positive. 
                               ; This is our `(and-guard must-be-real must-be-non-negative)`
   )

Kinds of contracts
------------------

We saw simple guards like ``must-be-real`` and also compound guards like ``and-guard``
and finally ``->``. ``must-be-real`` is a guard in its own right. ``and-guard``
needs two guards to make a guard, but at the end of the day is a way to construct
an ordinary guard just like `must-be-real`. However, ``->`` is a little different.
It combines guards for arguments and a guard for the result of a computation to
"chaperone" the computation around with the checks so that whenever we use
``distance-2d``, the checks will be applied and we'll be informed if they fail to
hold.

Hence Racket refers to contracts like ``real?`` and ``positive?`` as "flat contracts"
and those like `->` as "chaperone contracts". And yes, Racket lets you use an
ordinary predicate as a contract in these expressions. Such predicates will be
automatically turned into guards for our convenience.

`and/c` is therefore a "flat contract maker". In the ``racket/contract`` package,
contract words often end in `/c` to indicate that they're contracts, so that
the ordinary `and` which works on boolean values is distinguished from `and/c`.

More importantly, you also now see how you could've worked out a reusable
vocabulary to express these constraints under which an abstraction is
applicable ... just using beta abstraction!

A few more useful contracts
---------------------------

We defined ``must-be-non-negative`` like this --

.. code:: racket

   (define must-be-non-negative
      (lambda (val)
         (when (not (>= val 0.0))
            (error "Expected a non-negative value."))))

The `0.0` in there is awfully specific. If we abstract over it, we get the
more general idea -

.. code:: racket

   (define (must-be-at-least minimum)
      (lambda (val)
         (when (not (>= val minimum))
            (error "Expected to be at least the given minimum."))))

   (define must-be-non-negative (must-be-at-least 0.0))

.. admonition:: **Task**

   Work out the details of the beta-abstraction steps necessary to lift
   the ``minimum`` argument out like that and convince yourself that the
   manipulation we did there is indeed just beta abstraction.

This is basically what racket provides as ``(>=/c minimum)`` to express the same
idea.

.. code:: racket

   (define must-be-non-negative (>=/c 0.0))

``racket/contract`` similarly 
You can refer to the documentation of the `racket/contract` package for more
useful contract constructors, but the essence of what you need to know is
covered above.

.. note:: Racket's package is more sophisticated than what we described here
   and also provides mechanisms to customize the error message that gets
   displayed when a contract failure occurs. After all, without an appropriate
   error message, just knowing that "something was expected to be a real value"
   would be nearly useless to a programmer. So Racket's contract package goes
   some more distance to be helpful.

**Where** should you place contracts?
-------------------------------------

Now that you know how to define contracts, what are all the entities for which you
should define contracts? 

One possible answer to this question is "every abstraction" and that would not be
incorrect, since all real abstractions have limited applicability and it is useful
to capture their limitations in contracts. 

So let's ask a different question - **where** are contracts most useful to place?

This has an interesting answer -- wherever a contract violation is likely to help
us figure out the source of an error in our code that uses an abstraction.

When something goes wrong, we need to know which abstraction had its contract
violated. An abstraction we're using likely belongs to a "module" (usually just
a plain .rkt file) in a "package". How did we come to learn about the
abstraction? We probably read the documentation that came along with the
package. And what abstractions would a package bother to document? Would it
bother to document an internal utility definition needed only within a module?
Likely not. Therefore it is most useful for a module to declare contracts on
the abstractions it makes visible to external module users (i.e. programmers). 
For the module's own authors, having contracts on the internal definitions
is useful to debug their own code, but since someone using a module is not
going to be looking into these internal definitions, those contracts are not
so useful to them.

So from the perspective of someone else who's likely to be using your code, you
must *definitely* declare contracts for the abstractions "provided" by your
modules as it will help those using your modules to learn about the constraints
under which your abstractions apply and to debug their assumptions when they
happen to be incorrectly assumed. 

.. note:: The words provided by a module constitutes the "module boundary"
   where code outside the module interacts with code inside the module.
   We therefore say "declare contracts at module boundaries" to imply
   that contracts are expected by programmers on words provided by
   modules to the external world.

Should you also declare contracts on module-internal definitions -- i.e. the
definitions that are visible to and used only by your module code? In general,
for a well constructed module, if the contracts at its boundaries hold, then
all the constraints under which its internal definitions operate are expected
to be dealt with explicitly **without** any contract failures!! 

To understand why we would say that, imagine someone using your code
gets an error message by Racket saying --

.. code::
   Contract violation in the fifth argument to``frobnigator``.
   Expected: (struct munge ..)
   Got: (struct pinball-machine ..)

where none of those words occur anywhere in the documentation. This won't make
any sense to the module's user and won't help them figure out where their
problem is. Moreover, it really points to a problem **within** the module --
i.e. a bug in the module because once the contracts at the module boundary are
met, the programmer won't expect any further violations within the module
because they have no handle over that.

So if at all you do place contracts on internal definitions within a module,
they **MUST NEVER FAIL**!


