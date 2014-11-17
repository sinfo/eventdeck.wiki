# Members
 - Change emails: 
```db.members.update( {}, { $rename: { 'mails.sinfo': 'mails.main', 'mails.msn':'mails.microsoft', 'mails.ist': 'mails.institutional' } }, { multi: true } )```
 - Change facebook stuff: 
    - ```db.members.update( {}, { $rename: { 'facebook': 'badjoras' } }, { multi: true } )```;
    - ```db.members.update( {}, { $rename: { 'badjoras': 'facebook.username', 'facebookId':'facebook.id' } }, { multi: true } )```


# Comments
 - Rename markdown to text
```db.comments.update( { }, { $rename: { 'markdown': 'text' } }, { multi: true } )```
 - Remove html
```db.comments.update( { }, { $unset: { 'html': '' } }, { multi: true } )```


# Copy/Paste
```
use deck
db.dropDatabase();
use sinfo
db.copyDatabase('sinfo', 'deck');
db.dropDatabase();
use deck
db.members.update( {}, { $rename: { 'mails.sinfo': 'mails.main', 'mails.msn':'mails.microsoft', 'mails.ist': 'mails.institutional' } }, { multi: true } )
db.members.update( {}, { $rename: { 'facebook': 'badjoras' } }, { multi: true } )
db.members.update( {}, { $rename: { 'badjoras': 'facebook.username', 'facebookId':'facebook.id' } }, { multi: true } )
db.comments.update( { }, { $rename: { 'markdown': 'text' } }, { multi: true } )
db.comments.update( { }, { $unset: { 'html': '' } }, { multi: true } )

```