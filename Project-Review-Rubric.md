# Common Code Smells for Fwitter

## Not Memoizing `current_user` in `application_controller.rb`

Problem: Student does not set the `User.find` call in `current_user` to an instance variable thereby triggering unnecessary lookups on every method evocation.

Comment:

<pre>
Because in the lifespan of a request, you might call `current_user` multiple times, we'd prefer this method to only hit the database once and then 'cache' the user instance into an instance variable that could be returned on any subsequent call to `current_user`.

```ruby
def current_user
  @current_user ||= User.find(session[:id) if session[:id]
end
```

This pattern of conditionally setting an instance variable or returning it if it's already defined using the `||=` (or-equals) operator is called Memoization. ([read more](http://gavinmiller.io/2013/basics-of-ruby-memoization/) and [here](http://www.justinweiss.com/articles/4-simple-memoization-patterns-in-ruby-and-one-gem/)) 
</pre>