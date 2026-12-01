# Collecting Mars news, facts, and images

I used this project to practice pulling different kinds of information into one place. A news headline came from a page element, the planet facts came from an HTML table, and the hemisphere images required following links to individual pages.

The [scraping notebook](mission_to_mars.ipynb) is the best place to start. Its saved output includes a NASA headline about two quakes detected by InSight, a table of Mars facts, and the hemisphere image records from the original run. You can read those results directly on GitHub.

The [dashboard template](index.html) shows how the pieces were intended to fit together. The Flask and MongoDB scripts are a prototype. Reproducing a fresh scrape depends on the source sites’ current markup and a compatible browser driver.
