This page collects ideas for a planned cloud-based version of TagTime.

The ideas fall into a few categories: data entry, viewing history, and Beeminder integration.

## Data Entry

- Straight on the website, of course.
- Android (and iOS?) apps.
- Command-line tool
    - How many users depend on that one, as opposed to the Android app?

One key point here is that pings and tags should sync ~instantly across all the platforms.

## Viewing History

This has been the most significant weakness of the Android version in the past. You could scroll back, or export as a CSV file, but there were not good ways to track particular tags over time, and the data was not portable between phones.

With a cloud version the history should be unified and shared, naturally. In addition, it would be great to be able to view the density of particular (groups of) tags over time.

## Beeminder Integration

The main kinds of integration that I can see are:

- Stream a set of tags (eg. `work`) to a Do More goal.
- As above, but also with a "negative" set (eg. `distracted`) that cost a penalty if TagTime catches you drifting off.

Any more?

Also the previous integration was very heavy-handed, deleting all data and forcibly keeping Beeminder's data set matching the TagTime data exactly. @dreeves mentioned a one-week statue of limitations, but I (@shepheb) am not entirely sure what he meant.

# Plan

The real-time synchronization proposed here is a great fit for Firebase's real-time database. I plan to build this first as a web app, and then add the Android client. I'll make this into my 20% project at Google.