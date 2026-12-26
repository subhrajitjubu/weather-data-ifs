# weather-data-ifs

ECMWF IFS preprocess output for the heatmap viewer at
https://subhrajitjubu.github.io/srcc/geoheatmap.html and
https://subhrajitjubu.github.io/srcc/geomap_multiple.html.

One workflow (`ifs.yml`) schedules all four cycles from one notebook
(`src/singlelevel.ipynb`): it maps the cron schedule to `IFS_CYCLE=00/06/12/18`
and the notebook picks the cycle time (forecast horizon is capped at 72 h for
every cycle) and uses the newest published run for that cycle time. Manual runs accept a `cycle` input.

The four original notebooks (`src/singlelevel_00.ipynb`, `_06`, `_12`, `_18`)
are kept unchanged as references; they are not run by any workflow.

Data is served from this public repo via
`https://raw.githubusercontent.com/subhrajitjubu/weather-data-ifs/main/IFS/`.
