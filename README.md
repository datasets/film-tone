How warm, bleak, funny, slow or thought-provoking a film is, on 40 scales, for 11,182 films. It covers the same films as [films](https://github.com/datasets/films), joined by `wikidata_id`. **Non-commercial use only.**

## What stands out

- **The most meditative film is In the Mood for Love**, followed by Departures and Hana-bi.
- **The most humane is The Shawshank Redemption**, ahead of One Flew Over the Cuckoo's Nest.
- **The bleakest is The Machinist**, just ahead of Taxi Driver and Children of Men.

These count measured films only.

## How to read a score

Zero is the average of the 9,734 films MovieLens scored. A score of 1 is well above average, and 3 or more is exceptional. The scales describe a film; they don't say whether it's any good. `quality` does that.

## Where the scores come from

- **Measured (5,764 films, nearly all up to 2013).** MovieLens scored films on about 1,000 viewer tags. Each scale here averages a handful of related tags, listed in `datapackage.json`.
- **Estimated (5,418 films, including everything newer).** A simple model learned how the measured scores relate to the words in each film's Wikipedia article and to its genres, people, countries and decade on Wikidata, then predicted the rest. On films with known scores that it hadn't seen, its predictions had an average correlation of 0.77 with the real ones, and 0.76 on films from 2011 on when it learned only from earlier ones. The weakest scales are faith, sentimental, friendship and family life.

## Caveats

- **Estimates are cautious.** They vary about 0.6 times as much as measured scores, so newer films look more average than they are. Compare like with like, or stretch the estimates first.
- Tags reflect what MovieLens users notice, and they're mostly English-speaking film fans.
- Don't use the scores to judge whether a film suits children.

## Source and licence

Derived from the [MovieLens Tag Genome 2021](https://grouplens.org/datasets/movielens/tag-genome-2021/), under [CC BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/), so this dataset has the same licence. GroupLens doesn't endorse it. Please cite:

- Kotkov, Maslov and Neovius (2021), Revisiting the Tag Relevance Prediction Problem, [doi:10.1145/3404835.3463019](https://doi.org/10.1145/3404835.3463019)
- Vig, Sen and Riedl (2012), The Tag Genome, [doi:10.1145/2362394.2362395](https://doi.org/10.1145/2362394.2362395)

## Upkeep

A frozen snapshot, built on 25 December 2026. The build scripts are in the [films](https://github.com/datasets/films) repo.
