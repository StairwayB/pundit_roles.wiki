## Defining roles

Roles are defined with the `role` method. It receives the name of the role as it's first argument and the
options for the role as it's second. Additionally, you need to define a method which checks if
the user falls into that role. This method's name must be the name of the role with a question
mark at the end. For example, a `:correct_user` role's conditional method must be declared as
`correct_user?`.

Valid options for roles are:
`:attributes=> [Symbol, Hash], :associations => [Symbol, Hash], :associated_as => [Hash], :scope => [Proc]`

```ruby
role :correct_user,
      attributes: {show: [:name, ...]},
      associations: {show: [:posts]},
      associated_as: {posts: [:correct_user]}

role :admin_user
      attributes: {show: [:name, ...},
      associations: {show: [:posts]},
      associated_as: {posts: [:admin_user]}
      scope: lambda{resource.admin_scope}

private

def correct_user?
  @user.id == @resource.id
end

def admin_user?
  @user.admin?
end
```

Roles have two defining characteristics: 
* They are not inherited, because each is unique to the model in question. 
But since the name of the role is just the conditional method for the role,
without the '?' question mark, it is encouraged to inherit from an `ApplicationPolicy`, 
and define common `role` conditionals there. 
* If a `user` fulfills the conditionals of multiple roles, then the attributes and associations returned from the policy are the result of the merging of those roles. Example below.

### Users with multiple roles

```ruby
role :regular_user,
     attributes: {
       show: %i(username name avatar)
     }

role :correct_user,
     attributes: {
       show: %i(email phone_number)
     }

role :admin_user,
     attributes: {
       show: %i(email is_admin)
     }
```

Here, a user which fulfills the `admin_user` condition trying to access it's own model, would receive the 
attributes and associations of all three roles, without any duplicates, meaning the `permitted_show_attributes` would look like: 
```ruby
[:username, :name, :avatar, :email, :phone_number, :is_admin]
```

If the user is an `admin`, but is not a `correct_user`, it will not receive the `phone_number` attribute,
because that is unique to `correct_user` and vice versa.
