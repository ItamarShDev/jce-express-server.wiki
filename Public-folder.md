This Folder holds all the Client Side files.

These files are static files for the server.

The name of the folder is not mandatory, you can name is as you wish.
You cans also have multiple folder for different clients (for testing, or even for Admin pages)

To make this folder as the client side folder add this line to server's app.js:
```javascript
app.use(express.static(path.join(__dirname, 'public')));
```
> where app is the express object, and public is the folder.

####Be Aware!
> the main HTML file that you serve to the user (the one activating angular) is not here!, it is in the main views folder