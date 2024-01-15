Registering middleware in Express is as simple as binding the middleware to the [app object](http://expressjs.com/en/4x/api.html#app) by using the app.use() function.

For instance:

app.use((req, res, next) => {
console.log(`Time: ${Date.now()}`);
next();
})