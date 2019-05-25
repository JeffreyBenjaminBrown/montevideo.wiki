# Montevideo: like [TidalCycles](https://tidalcycles.org/index.php/Welcome), but harder to use!


I love [TidalCycles](https://tidalcycles.org/index.php/Welcome). It left me wanting a few things, though:

* An Applicative instance, 
so you could make a pattern whose events were transformations,
and apply it to another pattern.

* A convenient way to make scale patterns,
like the 12 bar blues.

* A way to send instructions to an ongoing note,
like "double the frequency".

* A data structure that was explicitly aware of the durations of patterns,
so that I could, e.g., glue a duration-2 pattern to a duration-3 pattern
and get a duration-5 pattern.


Montevideo permits all that. There are examples in the `docs/` folder.
