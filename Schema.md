When a user swipes on a picture, they add the restaurant to their `interests`, and their id is added to the corresponding restaurant's `interestedParties`. Whenever the restaurant has an even number of `interestedParties`, we can match the interested parties, save them into `proposedMeeting`, then remove them from `interestedParties`. If the two parties decide to meet up, the `proposedMeeting` is deleted, and an `acceptedMeeting` is created. After the meeting ends, the `acceptedMeeting` is deleted, a `completedMeeting` is created.

```json
"user": {
"id": 1,
"name": "Joe",
"interests": [1, 2],
"proposedMeetings": [1],
"acceptedMeetings": [2],
"completedMeetings": [3,4,5]
}
```

```json
"restaurant": {
"id": 1,
"name": "mcdonalds",
"zip": 94107,
"address1": "123 Street St.",
"interestedParties": [1,2]
}
```

```json
"proposedMeeting": {
"id": 1,
"parties": [1,2],
"restaurant": 1
}
```

```json
"acceptedMeeting": {
"id": 1,
"parties": [3,4],
"restaurant": 1
}
```

```json
"completedMeeting": {
"id": 1,
"parties": [8,9],
"restaurant": 1
}
```