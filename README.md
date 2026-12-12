# O-Joven Observatory — data pipeline

A data pipeline that turns official education and labor statistics for Arequipa, Peru into the indicators shown on the O-Joven dashboard: youth employment, what schools and training programs produce, what employers are hiring for, and the gap between the two. It is a project of Utah Valley University (the UNESCO Chair for Sustainable Futures and the FinTech Center), the Instituto de Gobierno y Desarrollo Humano, and Universidad La Salle.

I work on the data pipeline.

## Why this repo has no code

The working repository belongs to the observatory and runs on survey microdata, so it stays private. This page explains what the pipeline does and the parts I found interesting.

## What it does

Raw survey data goes in, trustworthy published indicators come out, and every step in between is checked:

- Government survey files are harmonized into one consistent schema across years, Arequipa only.
- Indicators are estimated the way survey data actually has to be estimated — using the survey weights and design-based standard errors, not a naive average that would understate the uncertainty.
- A set of statistical tests checks that the 95% confidence intervals really cover the truth about 95% of the time.
- Reliability rules decide what can be published: thin or noisy numbers are pooled, flagged, or suppressed rather than shown as if they were precise.
- A validation gate reconciles the results against the official published figures before anything is exported. If it does not match, nothing ships.

The clean output feeds a bilingual Power BI dashboard.

## Why I like this one

Most student data projects stop at a chart. This one has to be correct enough that a government institute and two universities will put their name on the numbers, which means the hard part is not the plotting, it is the statistics and the checks that keep a wrong number from ever reaching the dashboard.
