## Scopes

PunditRoles supports limiting scopes for actions which return a list of records. If you wish to do
this, define a scope option for a role as a `lambda`, and then call `policy_scope!` for the list you want to 
limit. It should look something like this: 
```ruby
role :guest,
    attributes: {
      show: %i(name avatar),
    },
    associations: {},
    scope: lambda{resource.where(visible_publicly: true)}

role :regular_user,
   attributes: {
     show: %i(username name avatar)
   },
   associations: {
     show: %i(posts followers following)
   },
   scope: lambda{resource.where.not(id: user.id)}
   
def index?
  allow :guest, :regular_user
end
```
Then in your controller you pass the list you want to limit based on what role the current user fulfills:
```ruby
def index
  @users = policy_scope!(User.all)
end
```
The `policy_scope!` method returns the scope for the role, or raises `Pundit::NotAuthorizedError` if the user is not allowed to perform the action. Since the syntax for permitting scopes is the same as the syntax for getting the permitted attributes and associations, you may use both `authorize!` and `policy_scope!` for the same action. A recommended usage is to use both: 
```ruby
def index
  @users = policy_scope!(User.all)
  permitted = authorize! @users
  render jsonapi: @users, fields: {users: permitted[:attributes][:show]}
end
```