The Lumen framework uses [nikic/FastRoute][fastroute] for its route manager, but it seems to be a subset of its features.

## Explore closure routes 
- Explore static route
````
$app->get('/fast', function () {
    return 'Faster';
});
````
- Explore route with placeholder using matching regexp for ids
````
$app->get('/fast/{id:\d+}', function ($id) {
    return 'Faster with id:' . $id;
});
````


[fastroute]: https://github.com/nikic/FastRoute#fastroute---fast-request-router-for-php