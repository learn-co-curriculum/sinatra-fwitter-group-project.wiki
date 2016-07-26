# Deprecated - if you want to update please see https://github.com/learn-co-curriculum/assessment-rubrics




# Common Code Smells for Fwitter

## Referencing `session` object instead of using `logged_in?` or `current_user` helper methods

### Problem:

Despite defining `current_user` and `logged_in?` helper methods, student authenticates users by inspecting session object directly in controller actions.

### Comment:
<pre>
You can use your `logged_in?` helper method here, which is preferable to referring to the session object directly.
</pre>
OR
<pre>
Your `current_user` method could be useful here.
</pre>
---
## Overloading ApplicationController

### Problem: 

Student implements all actions in `application_controller`

### Comment:

<pre>
This controller is overloaded. Consider separating your concerns by splitting some of these actions into separate controllers (i.e. a users controller and a tweets controller).
</pre>

### Converse:

<pre>
Great job splitting your actions among multiple controllers!
</pre>
---
## Manually performing user input validations on username and/or password

### Problem:

Student performs input validations, such as `params[:username] != ''`.

### Comment:
<pre>
I think you could use [ActiveRecord validations](https://learn.co/tracks/full-stack-web-development/sinatra/activerecord/user-authentication-in-sinatra) (e.g. `validates_presence_of :username`) to perform these types of checks more easily.
</pre>

### Converse:
<pre>
Great job using ActiveRecord model validations!
</pre>
---
## Not Memoizing `current_user` in `application_controller.rb`

### Problem: 

Student does not set the `User.find` call in `current_user` to an instance variable thereby triggering unnecessary lookups on every method evocation.

### Comment:

<pre>
Because in the lifespan of a request, you might call `current_user` multiple times, we'd prefer this method to only hit the database once and then 'cache' the user instance into an instance variable that could be returned on any subsequent call to `current_user`.

```ruby
def current_user
  @current_user ||= User.find(session[:id) if session[:id]
end
```

This pattern of conditionally setting an instance variable or returning it if it's already defined using the `||=` (or-equals) operator is called Memoization ([read more](http://gavinmiller.io/2013/basics-of-ruby-memoization/) and [here](http://www.justinweiss.com/articles/4-simple-memoization-patterns-in-ruby-and-one-gem/)).
</pre>
---
## Relying on `session[:id]` in `logged_in?`

### Problem: 

The student relies on the presence of `session[:id]` to check if they are logged in.

### Comment:

<pre>
It's better to rely on the successful call to `current_user` than only introspecting on the `session[:id]` value. In theory, a user might have an invalid `id` in their session which would make `logged_in?` return true even though that user would not be findable later. Also, because `current_user` is memoized, it makes sense to call it as early in the request cycle as possible, which generally is the first call `logged_in?`.

```ruby
def logged_in?
  !!current_user
end
```
</pre>
---
## Incorrect route `post /tweets/new` for tweet creation

### Problem:

Student posts to incorrect routes `/tweets/new`

### Comment:
<pre>
Typically, tweet creation would be posted to `/tweets` instead of `/tweets/new`.
</pre>
---
## Multi-step tweet creation in `post tweets`

### Problem:

Student uses multiple steps to create tweet (content) and associate to user

### Comment:
<pre>
The tweet creation and user association can both be accomplished in the same step:

``` ruby
@tweet = Tweet.create(content: params[:content], user: current_user)
```

or alternatively

```
@tweet = current_user.tweets.create(content: params[:content])
```
</pre>

OR (if they used the first approach)

<pre>
Another way to do this is to make use of the `has_many` relationship on User:
```
@tweet = current_user.tweets.create(content: params[:content])
```
Both approaches are good, but in some cases you may find this option useful.
</pre>
---
## Open tweet editing in `get tweets/:id/edit`

### Problem:

Student allows any user to edit an existing tweet.

### Comment:
<pre>
Shouldn't you verify a tweet belongs to the `current_user` (and not just that any user is logged in) before allowing them to edit?
</pre>

### Note:

If they do perform this check, it might be worth pointing out.
<pre>
I don't see a lot of students checking the tweet's user id. Good job!
</pre>
---
## Not checking user id in `patch /tweets/:id`

### Problem:

Student may have checked user access in edit action, but does not verify user owns tweet when POSTing update request. This could allow any user to update an arbitrary tweet.

### Comment:

<pre>
I would contend that you still want to double check the user's association to the tweet here. There are other ways to submit a PATCH/POST request than going through an HTML form...
</pre>
---
## Checking foreign key's in `delete '/tweets/:id/delete'` to ensure user's are associated with tweets or not using association finder methods.

### Problem: 

The student manually checks `tweet.user_id == current_user.id` instead of only finding tweets for that user.

### Comment:

<pre>
Prefer to find tweets that are already only associated to the `current_user` than to manually check the `user_id` foreign key of the tweet against the `current_user.id`

```ruby
tweet = current_user.tweets.find_by(id: params[:id])
if tweet && tweet.destroy
  redirect "/tweets"
else
  redirect "/tweets/#{tweet.id}"
end
```

We're using the association collection method provided by [`has_many`](http://api.rubyonrails.org/classes/ActiveRecord/Associations/ClassMethods.html#method-i-has_many) to query the user's tweets. 

Note the usage of [`find_by`](http://api.rubyonrails.org/classes/ActiveRecord/FinderMethods.html#method-i-find-by) vs [`find`](http://api.rubyonrails.org/classes/ActiveRecord/FinderMethods.html#method-i-find). Had we used `find` here, ActiveRecord would raise an error in the event that we could not find a tweet associated with this user. `find_by` will allow this action to fail gracefully, simply returning nil if the user is trying to delete a tweet that they do not have access to. 
</pre>
---
## Including bootstrap in layout.erb

### Comment:

<pre>
Above and beyond!
</pre>
---
## Including `.bundle` directory

### Problem:

Student submits pull request with over 3,000 files changed because the `.bundle` directory was included.

### Comment:
__Be sure to change both references to 'student' to the correct username.__
<pre>
Hi @student. Unfortunately, there were some extra files included in your submission that make it impossible to review your code. Could you please remove the `.bundle` directory and resubmit? You should be able to use these commands (`$` is the prompt):
```
$ git rm -r .bundle
$ git commit -m "Remove bundle directory"
$ git push
```
</pre>