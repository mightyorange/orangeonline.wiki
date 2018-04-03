- CloudKit Sync Delete Operation;

- CloudKit Download Change to Local (Query SyncToken, Download Change\Parse Change and Replace local);
- After-Sync App Local Refresh.

- Update Cloud According to Local Cloud-Unfinished Tasks;
- Conflict Handling (
    Display Two Version Let User Decide, 
    Left is original editor, Right is HTML, 
    Let user copy the difference to left one.
    When User Done, Enter normal editor change function (i.e save to local, force update to remote.)
    )


- RN Version; 4.8 ~ 5.8;
- CSS Theme; Continuesly Optimization;
- WebSite;
- Setting Page & Right-Click Context & Modal Beautify;
- ICON, Background Pic Design;

- User Experience Optimization:
    Create New Note, Jump to it;
    New Note Preview;
    ScrollBar Always Fixed to Active Item;
- Note FileSize Limitation;
- Global Yellow Message (When Cloud Login Error, show setting button.).


normal change:
2 seconds accumulate(electron_store process) --> batch records into array --> send batch records --> cloudkit emit suc event

tons of record (first login cloud):
accumulate 5 records(process)
reading five file --> batch records into array --> send batch records --> cloudkit emit suc event --> reading next five files.
    --> if emit error --> store unfinished item to cloud task

for unfinished cloud task:
setProxy. When App Bootsup(electron_store process), sync with cloud and scan it, figuring out conflicts then upload cloud tasks


App Bootsup --> Cloudkit bootsup --> load unfinishedCloudTask --> when incoming update request by other process, push into cloudTask. --> sync with last updated syncToken --> download a record --> check if cloudTask has Them --> if no --> replace old note with this one 
setProxy, watch length --> if > 0, load recources of five records, send to server;  Whenever cloudTask changed, save to local disk.

if conflict --> save the server file to local with new name --> store noteID into cloudTask file --> when app bootsup, check if there is noteid there, if yes show a system category named 'Conflict Item'  if user edit the note in another category, that's ok.

Useful Link :
https://stackoverflow.com/questions/36258502/why-has-object-observe-been-deprecated
