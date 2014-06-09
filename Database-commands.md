Access SINFO database:
```
mongo sinfo
```

Mark notification as unread to user:
```
db.notifications.update({}, {$push: {unread: "<userID>"}}, {multi: true});
```

Set all suggested speakers as selected
```
db.speakers.update( { status: "Suggestion" }, { $set: { status: "Selected" } }, { multi: true } )
```