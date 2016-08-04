### Goals ###
[Nanocubes](http://nanocubes.net/assets/pdf/nanocubes_paper.pdf) offers good performance in terms of query latency and memory footprint for "large multidimensional spatiotemporal datasets." However, the current [implementation](https://github.com/laurolins/nanocube), while functional is large and arguably complicated. Our goal  is to re-implement a subset of nanocubes with an explicit focus on simplicity, extensibility, and understandability. As concrete examples of these, we should be able to:

- Easily serialize and de-serialize the nanocubes data structure in a piece-wise fashion.
- Expose simple hooks for cube-scanning functions; we should be able to    
  `cube.forEachLeaf([](auto leaf) { cout << leaf.size(); });`

- Expose simple hooks for cube transformations
- Replace portions of the cube with functionally equivalent structures (i.e. sub in a flat list, tree, or hashedcube).

### Design ###
Abstractly, we can think of a nanocube as a function
    
    Cube :: Key -> Summary

Here we are interested in the case where

    Key = [DimensionKey] -- an address into a multi-dimensional space
    DimensionKey = [Bit] -- a binary address of an interval in a given dimension; so the dimension 
                         -- key [0, 1] represents the interval [0.25, 0.50] and [1, 1, 0] represents
                         -- the interval [0.75, 0.875].

and `Summary` is a commutative monoid (anything that has a zero value and a (+); numbers, matrices, bloom filters, sets, ...). To put things a little more concretely, we want to answer questions like "How many people live in this area on the map?" but area might be more than 2D and "how many" might mean something a little different.

In some cases it may be more natural to think of a cube as a curried function instead:

    Cube :: DimensionKey -> (DimensionKey -> ... -> (DimensionKey -> Summary) ...)

This is neat because we have an easy dummy implementation:

    simpleCube(Key k):
      summary = 0
      for d in data:
        if all(d.key in interval(dim) for dim in k):
          summary += d.value
      return summary

Good for testing!

Let's rephrase the cube this way:

    CubeLayer<T> :: DimensionKey -> T
    Cube :: CubeLayer<CubeLayer<CubeLayer<...<Summary>...>>>
    lookup :: Cube -> [DimensionKey] -> Summary
    lookup cube keys = reduce cube ($) keys -- Equivalent to cube(k1)(k2)(k3)...(kn)

A nanocube now is basically a Cube in which each layer is a tree. A prefix compressed nanocube is one in which we use a prefix-tree instead of a straight tree. This gives the second implementation:

    class TreeLayer<T>:
      string key_piece
      TreeLayer *zero_child
      TreeLayer *one_child
      T *next