### List routes
```ruby
Rails.sensible_routes
# => <SensibleRouteCollection:0x000016c71ba5dd6 @routes=[...]>
```

Pretty-print that for display with (0.1.0+)

```ruby
Rails.sensible_routes.map(&:request_line).each { |rl| puts rl }
```
    
    GET /
    GET /dumps
    POST /dumps
    GET /dumps/new
    GET /dumps/:id/edit
    GET /dumps/:id
    PATCH /dumps/:id
    PUT /dumps/:id
    DELETE /dumps/:id
    GET /sites/dash
    GET /search
    ...

### Normalize a parameterized route to its agnostic form
```ruby
Rails.sensible_routes.match_for('/dumps/12/edit').path
# => "/dumps/:id/edit"
```

### Find a route by action/controller
```ruby
Rails.sensible_routes.route_for(controller: 'dumps', action: 'edit').path
# => "/dumps/:id/edit"
```

This can be used to find the current route with `controller: controller_name, action: action_name` from a controller; `match_for` can too by using `request.original_url`:

```ruby
Rails.sensible_routes.route_for(controller: controller_name, action: action_name)
# => <SensibleRoute:0x000042ca7bb2 ...>

Rails.sensible_routes.match_for(request.original_url)
# => <SensibleRoute:0x000042ca7bb2 ...>
```

### List routes for a single controller
```ruby
Rails.sensible_routes.controller(:dumps)
# => <SensibleRouteCollection:0x000042ca7bb2 @routes=[...]>
```