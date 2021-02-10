Planning for updates / changes to aperinfo package


Want to redo "overview.py" and objects to be more general. Have Obs & Proc objects that are general and for all observations / processed data products. Then children objects for data releases and that have anything specific to data release, e.g., limited set of observations / data products, plus specific plots

`happili.check_cd` : Should check for C & D in calibration tables of an observation and mark if failed.

Generally, want to add functionality to Obs object to check for / return information on failed observations.