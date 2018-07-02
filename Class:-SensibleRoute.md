`SensibleRoute` represents a single route.

## Public Attributes
 - `@path`: the normalized, parameterized path at which the route can be accessed (e.g. `/labels/:id/edit`).
 - `@url_details`: from `ActionDispatch::Journey::Route#requirements`* - contains the controller and action, and any custom parameter format regexes.
 - `@parameters`: an array of URL parameter names as symbols. Doesn't include any parameters you may be using in the query string.
 - `@verb`: the HTTP verb used for the route (GET, POST, PATCH, DELETE etc.).
 - `@request_line`: the [HTTP Request-Line](https://tools.ietf.org/html/rfc2616#section-5.1), minus the protocol header and parameter-agnostic (e.g. `GET /labels/:id/edit`).

<sup>* I'd love to link to some API documentation for this, but the API documentation for `ActionDispatch::Journey` is nonexistent, so I... didn't bother.</sup>

## Public Instance Methods
### `#initialize(rt)`
You should _probably_ not use this, but... I guess it's there, if you have some use case I haven't thought of.

Initializes a new `SensibleRoute` instance, populating its details from the supplied Rails-native route.

**Parameters:**
 - `rt`: a Rails-native Journey route, as can be found in `Rails.application.routes.routes` (not a typo).

**Returns:** a new SensibleRoute instance.

### `#match?(path)`
"Is this path served by the route this instance represents?" Given a pathname from a URL, will tell you whether or not the route represented by the current instance would serve that path. **Beware:** this method completely ignores HTTP verbs - you may have routes for both `GET /labels/:id/edit` and `PATCH /labels/:id/edit` - a `SensibleRoute` instance for either route will respond true to a path for either route, because they're the same path with different verbs.

**Parameters:**
 - `path`: a URL pathname (string).

**Returns:** a boolean.

**Examples:**  
Assume `rt` is a `SensibleRoute` instance for `{ controller: :labels, action: :edit }`, with a path of `/labels/:id/edit`.

```ruby
rt.match? '/labels/:id/edit'
# => true

rt.match? '/labels/22901/edit'
# => true

rt.match? '/labels/22901'
# => false
```

## Public Class Methods
### `SensibleRoute.hook_rails`
This method is for use in gem initialization - see the [Installation section](https://github.com/ArtOfCode-/sensible_routes#installation) of the README. Once Rails is fully loaded, calling `hook_rails` monkey-patches the `#sensible_routes` method into the Rails module so it's available in your app.

**Parameters:** None.

**Returns:** Nothing useful.