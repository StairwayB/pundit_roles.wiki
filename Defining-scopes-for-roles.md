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
  authorize! @users
  render jsonapi: @users, fields: {users: permitted_show_attributes}
end
```

#### *Important*: Scope declaration order

While attributes and associations for roles are merged, scopes are **not**! This means that whenever you wish to authorize a 
list of records,you must take care in what order you define the roles. PunditRoles will go over the allowed roles in a query 
method in the order in which they were defined, and when it finds a role that the user fulfills, 
it will return the scope for that role.

Take this example, where there are two roles permitted for an `index` action: `regular_user` and `:admin_user`:
```ruby

role :regular_user, scope: lambda{resource.regular_user}
role :admin_user, scope: lambda{resource.admin_user}

def index?
  allow :regular_user, :admin_user
end

private

def regular_user?
  @user.present?
end

def admin_user?
  @user.admin?
end
```

Whenever an admin tries to access the `index` action, PunditRoles will first check if the admin is a `regular_user`,
which will be true, since admin is in fact logged in. Therefore, it will return the scope defined for `regular_user`,
instead of the scope defined for `admin_user`. This is not the desired behaviour. In order to avoid this, the `index?` 
method needs to look like this:
```ruby
def index?
  allow :admin_user, :regular_user
end
```
In this case, `admin_user` is evaluated before `regular_user`, so admins will correctly get their own scope, instead of the
`regular_user` scope.

* The rule is: whenever a role supersedes another, declare that role first. If two or more roles are exclusionary,
meaning that there is no way that a user can fulfill more than one of these roles, then the order in which they are declared
does not matter. The guest role can be declared wherever, since PunditRoles will always evaluate whether the user is a 
`guest` first. 