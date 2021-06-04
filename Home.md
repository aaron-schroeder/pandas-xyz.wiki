## Background

This project originated as the part of my 
[spatialfriend package](https://github.com/aaron-schroeder/spatialfriend) that
handled elevation smoothing and statistics like gain and loss. Lately, I've 
been interested in keeping my work in more self-contained modules with lighter
dependencies, so I split it out.

---

## Introduction

Determining one's elevation on Earth's surface has become a lot easier thanks
to high-accuracy consumer GPS products and digital elevation models (DEMs) of
Earth's topography. Still, there are errors in GPS location and in every Earth
surface model. When working with elevation and position time series, for example
calculating instantaneous slopes during a trail running workout, stricter 
requirements are placed on the data. Even with a perfectly accurate DEM,
inaccurate GPS data can yield totally unreasonable elevation profiles and path
slopes, documenting work or elevation gain that the runner did not actually do.
The same can be said for a perfectly accurate GPS trace on an inaccurate DEM.

<!--The goal of this project is to take GPS data of all resolutions, and return
geospatial data and calculations that actually match the athlete's experience.-->
The goal of this project is to wrangle messy or unreasonable elevation data, and
return stats and time series that actually match the athlete's experience.
No more unreasonably steep slopes or noisy data in your elevation profile 
making running power calculations meaningless (if you are into that kind of 
thing). No more wondering if those elevation measurements you read on GPS device
or barometric altimeter are accurate. No more apples to oranges data comparisons
because of differences between devices or datasets.

<!-- This applies to py-distance, not this one: -->
<!-- No more adding to your workout's distance because your GPS was drifting around while you were 
waiting at a stoplight. -->

<!-- This package is all about being able to hit record on that device, head
out for your run/hike/bike ride, and forget about it. Bring that messy
activity file and we will process the data once it is all done. -->

## The Elevation Smoothing Algorithm

The algorithm I apply to filter elevation time series is based on a paper produced by
the National Renewable Energy Laboratory. Their algorithm is meant to smooth the elevation
time series of a moving vehicle for more reasonable estimates of road grades for energy consumption
models. This actually isn't that different from my end goal of smoothing elevation series for
more reasonable estimates of elevation gain and energy consumption by ambulating humans!
The paper is included in the 
[resources folder](https://github.com/aaron-schroeder/pandas-xyz/blob/master/resources/elevation_filtering_nrel.pdf)
