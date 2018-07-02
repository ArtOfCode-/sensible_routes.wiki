`SensibleRouteCollection` is, as its name suggests, a collection of `SensibleRoutes`. This needed to be more than an array so that you could have useful methods on it, but it's still array-like in that it responds to many of the same calls. Hence, many of the methods defined on this class function in the same way you'd expect them to on Array, but they're documented here anyway.

## Public Instance Methods
### `#initialize(**opts)`
As with `SensibleRoute#initialize`, you should _probably_ not have cause to use this, but it's there if you do.

Initializes a new collection. Call with no arguments to initialize an empty collection that you can add to individually; or, to initialize from an existing array, call with the `routes` option.

**Parameters:**  
 - *[optional]* `opts[:routes]`: an array of routes to initialize the collection to

**Returns:** a new `SensibleRouteCollection` instance.

**Examples:**
```ruby
col = SensibleRouteCollection.new
Rails.application.routes.routes.each do |rt|
  col.add(SensibleRoute.new(rt))
end
```

```ruby
routes = Rails.application.routes.routes
some_routes = [routes[3], routes[9], routes[27]]
col = SensibleRouteCollection.new(routes: some_routes)
```

### `#match_for(path)`
Find a route from the collection that is responsible for serving the specified path. Using [`SensibleRoute#match?`](https://github.com/ArtOfCode-/sensible_routes/wiki/Class:-SensibleRoute#matchpath), this checks every route in the collection to find a route that matches the specified path, and returns the first match.

**Parameters:**  
 - `path`: the URL pathname that you want to find a match for.

**Returns:** a `SensibleRoute` instance for the specified path, or `nil` if none could be found.

**Examples:**
```ruby
Rails.sensible_routes.match_for('/labels/12/edit')
# => <SensibleRoute:0x000046ca23b1 ...>
# or, more usefully:
Rails.sensible_routes.match_for('/labels/12/edit')&.path
# => '/labels/:id/edit'

# Find the route that's serving the current request:
Rails.sensible_routes.match_for(request.original_url)&.request_line
# => 'GET /labels/:id/edit'
```

A warning: using `#match_for` to find the current route won't work in every case. If you have `resources :labels` defined in your `routes.rb`, then the route for `{ controller: :labels, action: :edit }` will be defined before the route for `{ controller: :labels, action: :update }`, and hence will appear before it in `Rails.sensible_routes`. Now, if you have a request to `{ controller: :labels, action: :update }` (that is, with a Request-Line of `PATCH /labels/:id/edit`), and you use the above code to find the current route, you'll get the route for `{ controller: :labels, action: :edit }` instead, due to them both having the same path but different verbs. Use `#route_for` to overcome this.

### `#route_for(**url_details)`
Find a route that matches the specified URL requirements. Intended to be used to find routes by action and controller, but can *technically* also be used to find routes with a particular custom parameter format regex. You can probably ignore that, though.

**Parameters:**  
 - `url_details`: a hash of URL details that the route's `@url_details` must contain.

**Returns:** a `SensibleRoute` instance, or `nil` if none could be found.

**Examples:**
```ruby
Rails.sensible_routes.route_for(controller: 'labels', action: 'edit')
# => <SensibleRoute:0x000082ba3c9f ...>
# more usefully:
Rails.sensible_routes.route_for(controller: 'labels', action: 'edit')&.path
# => '/labels/:id/edit'

Rails.sensible_routes.route_for(controller: controller_name, action: action_name)&.request_line
# => 'PATCH /labels/:id/edit'
```

As illustrated above, this solves the issue that `#match_for` has when finding the current route.

A different warning, however: since `ActionDispatch::Journey::Route#requirements` gives us `@url_details` with string names, and since I haven't bothered doing any type normalization, this won't work with symbols - if you call `route_for(controller: :labels, action: :update)`, you'll get `nil`.

### `#controller(controller)`
Find all routes in the collection belonging to the specified controller. This one *will* work with string or symbol names.

**Parameters:**  
 - `controller`: the name of the controller whose routes you wish to find.

**Returns:** a new, filtered, `SensibleRouteCollection`.

### `#without(*paths)`
Get a new collection that doesn't include the routes that serve the specified paths. In essence, loops over all the routes in the collection, and if any of them return `true` to `#match?` to any of the specified paths, they're thrown out.

**Parameters:**  
 - `paths`: a list of URL pathnames whose routes you want to exclude from the returned collection.

**Returns:** a new `SensibleRouteCollection` without the specified routes.

**Examples:**
```ruby
# i.e. "all routes from the labels controller except show":
Rails.sensible_routes.controller(:labels).without('/labels/21927')
# => <SensibleRouteCollection:0x00008b1d5ffe @routes=[...]>
```

### `#add(new)`
Add a route to the collection. The new route will be appended to the internal routes array, because the order the routes are in doesn't really matter. Again, you probably don't need to use this.

**Parameters:**  
 - `new`: a `SensibleRoute` instance to add to the collection. No type checking is done, so calling code is responsible for not messing things up by adding the wrong type.

**Returns:** Nothing useful.

See examples above for `#initialize` for a usage example of `#add`.

### `#to_a`
Return the collection as a pure array.

**Parameters:** None.

**Returns:** An array of `SensibleRoute` instances.

### `#[](idx)`
Get a route at a particular index within the collection. I'm not entirely sure this is a useful thing to have given that a route collection doesn't have any particular inherent order, but there it is.

**Parameters:**  
 - `idx`: the index from which to return a `SensibleRoute` instance.

**Returns:** a `SensibleRoute` instance.

### `#first`
Equivalent to `self[0]`.

### `#last`
Equivalent to `self[-1]`.

### `#select(&block)`
Get a new collection containing only those routes that match the condition provided by the block given. AKA: filter (for you JS folks) or where (for you Linq/SQL folks). Works the same as `Array#select`.

**Parameters:**  
 - `&block`: a block that defines the select condition - when passed a `SensibleRoute` instance, if the block returns true the route will be included in the final returned collection.

**Returns:** a new, filtered, `SensibleRouteCollection`.

### `#map(&block)`
Apply a transformation to each item of the collection and return the result of each in an array. Again, `Array#map`.

**Parameters:**  
 - `&block`: a block that defines the transformation. The return value of the block when passed a `SensibleRoute` instance will be added to the returned array.

**Returns:** an array.

### `#each(&block)`
Iterate through the collection, applying the specified block to each element. Think `Array#each`, of course.

**Parameters:**  
 - `&block`: a block that will be executed for every element of the collection.

**Returns:** `self`