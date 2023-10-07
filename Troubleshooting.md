## You need to enable JavaScript to run this app
### ReactJs project
package.json
```json
{
  "proxy":"http://192.168.0.170:3000/",
  "name": "client",
  "version": "0.1.0",
  "private": true,
}
```
### Using with Express server
package.json
```json
{
  "homepage": ".",
  "proxy":"http://192.168.0.170:3000/",
  "name": "client",
  "version": "0.1.0",
  "private": true,
}
```
```javascript
// 👇️ serving static files from build directory
app.use(express.static(path.join(__dirname, 'build')));

// 👇️ catch-all route
app.get('/*', function (req, res) {
  res.sendFile(path.join(__dirname, 'build', 'index.html'));
});
``` 
## Unable to run mongodb using Macbook M1
Allow in Security & Privacy
```vim
$cd mongodb/bin/
$./mongod

Allow mongod in System Preference -> Security & Privacy -> check and allow only 
```
#### Unable to change dbpath
/var/root/Desktop/data/db not found
```vim
Create the folder /data/db/ in Desktop then run as sudo the command below

$cd mongodb/bin/
$sudo ./mongod --dbpath ~/Desktop/data/db

```
### Error database connection in localhost
Makesure to use the ip based of localhost
```javascript
const client = await MongoClient.connect("mongodb://127.0.0.1:27017");
```