Access SINFO database:
```
mongo sinfo
```

Mark notification as unread to user:
```
db.notifications.update({}, {$push: {unread: "<userID>"}},{multi: true});
```