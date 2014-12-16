**WORK IN PROGRESS**

# Rationale

Right now we focus on highly *visible* and *visual* metrics. This is great, because we can quickly if, when and how things go wrong. However, we want to:

- quantify how well the entire system is behaving,
- quantify how well individual components are behaving,
- use these metrics to judge current development,
- use these metrics to guide future development.

# Generic properties of metrics

## A/B testing

The easiest way to resolve this problem is to do A/B testing.

## User error vs system error

This is generally useful, and we've already discussed adding a "user error" state to groups, so we should simply:

- do that, and
- make it available for metrics calculation.

## Per group vs aggregate, measuring regret

It is important that metrics that measure bad things happening measure "regret", i.e. positive values mean something bad happened, zero is ideal. This prevents aggregate errors from canceling out. For example, if we were to measure the difference between

## Delta asymmetry

Under-provisioning and over-provisioning by the same amount is not equally bad. Being over capacity may cost marginally more money, but under-provisioning usually comes with service degradation. Mathematically, the derivative of the `delta -> regret` function isn't symmetrical: it is greater below zero than above zero.

Under- or over-provisioning by the same amount near the desired capacity is not as bad as under- or over-provisioning far away from the desired capacity; large discrepancies need to be punished much more severely than small ones. Mathematically, the derivative of the `delta -> regret` function isn't constant; it's low near zero, and high away from zero.

A simple function that does this is (and measures regret, not delta) is `x ** 2 if x < 0 else x ** 1.6`. It looks like this:

![plot](https://cloud.githubusercontent.com/assets/97816/5458540/e9db381c-8507-11e4-9ab0-b58884f42023.png)

# Specific metrics

## Desired/actual delta, integrated over time

TODO: this thing needs a good name.

This metric has upsides and downsides. It is a high-level aggregate metric, which is good because it measures how much we failed to do what was asked, but is bad because it doesn't

## Time to convergence
