TODO: Move these notes to repo?

# ERPs replaced with Distributions

* [Documentation](http://webppl.readthedocs.io/en/dev/distributions.html)
* Issue [#246](https://github.com/probmods/webppl/issues/246)
* Issue [#268](https://github.com/probmods/webppl/issues/268)

A primitive distribution is now represented as a `Distribution` object rather than an `ERP` and an array of parameters.

Each `ERP` is replaced with a function to create a corresponding `Distribution`. These functions take an object containing named parameters as their only argument.

## Sampling

As a result, the `sample` primitive now takes a `Distribution` as its only argument.

An example makes this clearer:

```js
// previously
sample(gaussianERP, [0, 1])
// now
sample(Gaussian({mu: 0, sigma: 1}))
```

The sampling helper functions still exist:

```js
gaussian(0, 1) // still works
gaussian({mu: 0, sigma: 1}) // also works
```

## Scoring

The score (log probability) of a value under a `Distribution` can be computed like so:

```js
// previously
gaussianERP.score([0, 1], x)
// now
Gaussian({mu: 0, sigma: 1}).score(x)
```

Note: The preferred way to compute the score may soon become `score(dist, x)`.

Computing the score of a value under a marginal distribution is a special case of this:

```js
var marginal = Enumerate(flip)
// previously
marginal.score([], x)
// now
marginal.score(x)
```

## categoricalERP & deltaERP

Previously `deltaERP` and `categoricalERP` were not ERPs, they were functions that returned ERPs. This inconsistency has been remove -- `Categorical` and `Delta` are each represented as a `Distribution`.

```js
// sampling
// previously
sample(categoricalERP([.5, .5], [a, b]), [])
// now
sample(Categorical({ps: [.5, .5], vs: [a, b]}))

// scoring
// previously
categoricalERP([.5, .5], [a, b]).score([], a)
// now
Categorical({ps: [.5, .5], vs: [a, b]}).score(a)

// sampling
// previously
sample(deltaERP(val), [])
// now
sample(Delta({v: val}))

// scoring
// previously
deltaERP(val).score([], x)
// now
Delta({v: val}).score(x)
```

## Misc

* `multiplexERP` has been removed.

# Unified Inference Interface

* [Documentation](http://webppl.readthedocs.io/en/dev/inference.html)
* Issue [#86](https://github.com/probmods/webppl/issues/86)

The `Infer` function now provides a unified interface for computing marginals/performing inference. For example:

```js
// previously
MCMC(function() {
  // some code
  //
}, {samples: 1})

// now
Infer({method: 'MCMC', samples: 1}, function() {
  // some code
  //
})
```
