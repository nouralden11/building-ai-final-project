# Transit Hunt: finding exoplanet transits in TESS light curves

Building AI course project

## Summary

Transit Hunt reads the brightness measurements of a star and decides whether the small, repeating dip in that curve is a planet passing in front of it or a false alarm. It turns tens of thousands of raw candidates into a short ranked list worth a human's attention.

## Background

The TESS space telescope measures the brightness of hundreds of thousands of stars, and its pipeline flags anything that dips. Most of those flags are not planets: they are eclipsing binary stars, pulsations, or artefacts from the camera. Each real candidate then needs expensive ground-based telescope time to confirm, so the bottleneck is not finding signals, it is deciding which ones deserve a second look.

My personal motivation: I worked on a NASA Space Apps project that compared telescope images of the same target across different dates, and the next question I wanted to answer was what happens when you follow one star in time instead of comparing snapshots. A light curve is exactly that.

## How is it used?

The user enters a star identifier, or uploads a light curve file downloaded from the TESS archive. The tool returns:

* the detected period and the folded light curve, plotted
* a probability between 0 and 1 that the dip is a genuine transit
* the features that drove the decision (depth, duration, symmetry, secondary dip)

It is used by students and citizen scientists before they ask for telescope time, and as a teaching tool in astronomy clubs: it shows what a transit really looks like in data. It has to run on a normal laptop, or on a phone for the pre-computed cases.

## Data sources and AI methods

Data:
* TESS light curves from the public MAST archive, already reduced and ready to download
* the TESS Objects of Interest catalogue as positive labels
* the TESS false positive catalogue as negative labels, so eclipsing binaries are learned rather than assumed away

Methods:
* fold the curve at the detected period and extract a small set of physical features
* logistic regression as the baseline, since it is interpretable and easy to explain
* gradient-boosted trees on the same features
* nearest neighbour against known confirmed and known false positives, as a check on the models

## Challenges

* The classes are heavily imbalanced: real planets are rare next to false positives.
* Eclipsing binaries can produce a dip almost identical to a planet, and only a secondary eclipse or a velocity measurement separates them.
* The choice of detrending changes the depth you measure, so results are sensitive to preprocessing.
* The model can only rank candidates. It cannot confirm a planet, and it must never be presented as a discovery.
* Signals from large stars and grazing orbits sit right on the boundary, so the honest output is a probability, not a yes.

## What next?

* Add radial velocity measurements where they exist, so the model can move from candidate ranking to confirmation support.
* Extend from pre-reduced light curves to raw full-frame images.
* Package it as a small citizen-science page in Arabic and English, so school students in Egypt can triage real TESS candidates themselves.

## Acknowledgments

* README template by Reaktor Innovations and University of Helsinki for the Building AI course.
* TESS data and the TESS Objects of Interest catalogue, NASA / MAST archive.
* Inspired by my NASA Space Apps team, Astro Changers.
