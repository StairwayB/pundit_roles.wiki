## Authorizing Associations

Authorizing associations is done by passing the requested associations to the `authorize!` method.
The format is the same as the format for the `includes` method:
```ruby
class UsersController < ApplicationController
    def show
      user = User.where(id: 1).includes([:followers, {posts: [:comments]}]).first
      authorize!(user, associations: [:followers, {posts: [:comments]}])
      # then you just render the results, using the helper methods 
      render jsonapi: user, include: permitted_show_associations, fields: permitted_show_attributes
    end
end
```

PunditRoles goes through the requested associations recursively and calls their respective policies. Once it's done, it
will update the various instance variables with the results. You may use the [helper methods](#temp) to render the results.

#### *Important*

* Only the **primary** model is authorized, meaning that PunditRoles will not run the 
query methods(i.e. `allow :correct_user, ...`) or the conditional methods of the roles in associated policies!
This means that you must specify which roles correspond to which roles in associated policies.

### Defining associated roles
Associated roles are defined with the `associated_as` option for the `role` method in Policies. Associated roles
are always defined in the Policy of the model *to which* the other model is associated. So if `User` is the primary model
in the request, and `Post` is the associated model, associated roles are defined in the `UserPolicy`. You may also 
define associations(and the associated roles) from `Post` to `User`, in case you have an endpoint where the primary model is `Post`. 

You only need to define associated roles for immediate associations. For example, if `User has_many Post` and `Post has_many Comment`,
for the `UserPolicy`, you will only need to specify which `role` from `PostPolicy` corresponds to which role from
`UserPolicy`. Then you define which role in `PostPolicy` corresponds to which in `CommentPolicy` and so on.

The example below will illustrate how to achieve this:

```ruby
class UserPolicy < ApplicationPolicy
  role :regular_user,
       attributes: {...},
       associations: {show: [:posts]},
       associated_as: {posts: [:regular_user]}
       
  role :correct_user,
         attributes: {...},
         associations: {show: [:posts]},
         associated_as: {posts: [:regular_user, :correct_user]} # is associated as :correct_user to posts. 
                                                                # it is necessary to add :regular_user there too
                                                                # if the :correct_user role does not contain all of the 
                                                                # attributes of the :regular_user role
         
  def show? 
    allow :regular_user, :correct_user
  end
end

class PostPolicy < ApplicationPolicy
  role :regular_user,
       attributes: {...},
       associations: {show: [:comments]},
       associated_as: {posts: [:regular_user]}
       
  role :correct_user,
         attributes: {...},
         associations: {show: [:comments]},
         associated_as: {posts: [:regular_user]} # is NOT associated as :correct_user to comments
end

class CommentPolicy < ApplicationPolicy
  role :regular_user, # both :correct_user and :regular_user in PostPolicy will be a :regular_user here
       attributes: {...}
       
  role :correct_user,
       attributes: {...}
end
```

### Default Role
You may also set default roles in a Policy, for when the Policy is evaluated as an associated Policy: 
```ruby
DEFAULT_ASSOCIATED_ROLES = [:guest]
```

If no associated_as roles were provided in the primary model's Policy, then the Policy will return the attributes 
of the default roles. If both were provided, it will return the uniquely merged attributes. 
If neither default or associated_as roles are provided, an exception will be raised. 