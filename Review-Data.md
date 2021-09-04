We can store a user's reviews data into it's own file; it can be created once daily to backup all reviews.

format:

reviews/uid/date

In the app, we store revision attempts data into a Hive box `revisionBox`. It has a key of deckId with a value of its cards' attempts. The data object is of type class `CardRev` (could be named `DeckRevAttempts`). It's a map of card index integer to list of `(attempt, secondsSince)`.

We need to back this data up to Google Cloud Storage. Use cases are following:
### Use Cases
 1. **Data Analysis & Prediction Model building**: we need user-card-wise aggregation
 2. **User data cross-device sync**: user-wise aggregation

Firebase Storage [charges $0.05/10k](https://firebase.google.com/pricing) for upload operations. Many uploads and downloads degrades user experience too.

Formats of storing data:
### Formats
 1. _date/user/deck->cardMap_: data is stored in nested files; 20201101/uid/deckId -> {1: [atts], 2: [atts]}
    Here, downloads/uploads are many; realtime data stream is doable. This format can be confusing: whether to aggregate all previous card 
    attempts or just for that date? In case of no aggregation, it needs to be done on backend. If aggregation is done on client-side, then we are storing repetitive data and all data for previous dates is redundant and realtime data stream is again not expensive. If we delete all the previous data, then this format is useless.
 2. user/deck->cardMap: date-wise storage is not done here; date can be inferred from attempt where we store `secondsSince`
    Here, download/upload are as many as previous 1. Getting realtime data stream is prohibitive.
 3. user -> deckMap: similar to 2. Too many uploads/downloads and that too of large size. Finding realtime data stream is prohibitive as in 2.
 4. timestamp/user/deck-card-attempts: for every 15 min rounded timestamp, we have user-specific file where we store deckMap. Here upload needs to be figured out but otherwise downloads are non-existent and uploads guaranteed to have an upper bound (in double digits / user). Here realtime data stream is figureoutteable. But for usecases 1. & 2., we need backend aggregation jobs.

In case of 2., we can write a daily cron job that writes reads and writes data in user/deck->cardMap format; uploads and downloads are done once for each user-deck; we have to do client-side aggregation which btw is already being done for reminder prediction algorithm. We can simply read from that `CardRev` & upload it to cloud. Do we need to download object file in this case? It's tricky. For the same device - not, but for device sync - yes. We also have data aggregated user-deck-card wise, so that serves both use cases 1. & 2.