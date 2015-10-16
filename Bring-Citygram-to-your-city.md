Thanks so much for considering bringing Citygram to your city.  This page will attempt to give you everything you need to know to make that happen, as quickly as possible.

## Create a dataset to add.

For more information on what makes a good dataset for Citygram, check out [Citygram Dataset Best Practices](https://github.com/codeforamerica/citygram/wiki/Citygram-Dataset-Best-Practices) page.  Once you're satisfied that a satisfactory source exists, fork [citygram/citygram-services](https://github.com/citygram/citygram-services), create a file like one of [these examples](https://github.com/citygram/citygram-services/tree/master/lib/spy_glass/registry), and submit a pull request when you're done.

When you are working on the service locally, you may find [this site](http://geojsonlint.com/) helpful.  When you get a successful response locally, paste the results from your web browser window into the field and verify that you've placed the events in the correct location.

## File a Citygram pull request

The Citygram pull request accomplishes three goals:

1. Adds your city to [cities.geojson](https://github.com/codeforamerica/citygram/blob/master/config/cities.geojson)
1. Adds a background image suitable for your city.
1. Gives the Citygram operator information about the dataset you've created in Step 1 needed to bring you online.

This [pull request](https://github.com/codeforamerica/citygram/pull/207) satisfies all three requirements, and is an excellent reference for bringing your city online.   More information about this phase is available at [Going Live](https://github.com/codeforamerica/citygram/wiki/Going-Live).  You can reference your own running install of this codebase to verify cities.geojson and the background image have been supplied successfully.   [This data](https://github.com/codeforamerica/citygram/wiki/Going-Live#adding-your-datasets-to-the-database) can help you understand what information to provide in the gist.

## Celebrate!

Tell the world about it!

