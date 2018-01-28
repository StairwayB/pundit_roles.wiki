### Defining policies

If you're reading this, you should be already familiar with [Pundit](https://github.com/elabs/pundit), but if not, policies are defined under `app/policies`, they should be named as the model class suffixed with _Policy_, ex: `PostPolicy`. 

For PunditRoles, the policies should also inherit from `Policy::Base` or from a Application Policy which inherits from `Policy::Base`

### A basic policy

PunditRoles operates around the notion of _**roles**_. Each role needs to be defined at the Policy level
and provided with a conditional method that determines whether the `@user`(the `current_user` in the context of a Policy) falls into this role. Additionally, each role can have a set of options defined for it(like _attributes_, _associations_ and _scope_). A basic example for a UserPolicy would be:

```ruby
class UserPolicy < ApplicationPolicy
  role :regular_user,
       attributes: {
         show: [:username, :name, :avatar, :created_at)
       },
       associations: {
         show: [:posts, :followers, :following]
       },
       associated_as: {
         posts: [:regular_user],
         followers: [:regular_user],
         following: [:regular_user]
       },
       scope: lambda{resource.regular_user_scope}

  role :correct_user,
       attributes: {
         show: [:email, :phone_number, :confirmed_at, :updated_at],
         update: [:username, :email, :password, :password_confirmation, :current_password, :name, :avatar]
       },
       associations: {
         show: [:settings],
         save: [:settings]
       },
       associated_as: {
         posts: [:correct_user], 
         followers: [:correct_user], 
         following: [:correct_user],
         settings: [:correct_user]
       }
  
  # in the query methods, you define the roles which are allowed for the particular action
  def show?
    [:regular_user, :correct_user]
  end

  # or with the allow helper method:
  def index?
    allow :regular_user, :some_other_role
  end

  def update?
    allow :correct_user
  end

  private 
  
  # conditional method for :regular_user role
  def regular_user?
    @user.present?
  end

  # Conditional method for the :correct_user role
  def correct_user?
    @user.id == @resource.id
  end

end
```
* How scopes work can be found in the [Scopes Wiki page](https://github.com/StairwayB/pundit_roles/wiki/Defining-scopes-for-roles)
* How associations work can be found in the [Authorizing Associations Wiki page](https://github.com/StairwayB/pundit_roles/wiki/Authorizing-Associations)
* PunditRoles has a built-in `:guest` role for users who are not logged in. Read more about it on the [Guest Role Wiki](https://github.com/StairwayB/pundit_roles/wiki/The-Guest-role)

In this example, the `:correct_user` role has fewer attributes and associations defined than the `:regular_user` role. This is because roles are not exclusionary. Users may have one role, or they may have multiple roles in the context of the model they are trying to access. You may find out more about this in the [Defining Roles Wiki](https://github.com/StairwayB/pundit_roles/wiki/Defining-roles) 

### Using it in the controller

In your Controller, you simply call the `authorize!` method for the action you want authorized.
```ruby
class UserController < ApplicationController
  def show
    @user = User.find(params[:id])
    authorize! @user
    render jsonapi: user, fields: permitted_show_attributes
  end
end
```
* this example uses the [jsonapi-rails](https://github.com/jsonapi-rb/jsonapi-rails) gem for serialization.

The `authorize!` method will update some instance variables with the permitted attributes and associations for the current user. These are:
* `@pundit_primary_permissions`
* `@pundit_association_permissions`
* `@pundit_attribute_lists`
* `@pundit_permitted_associations`

Of these, the last two are the most useful. However, since these are complex hashes containing potentially hundreds of attributes, helper methods are available to access specific parts of it. The most commonly used would be:
* `permitted_show_attributes`, `permitted_create_attributes` and `permitted_update_attributes`, which can be used to get the permitted attributes for each type of action.
* `permitted_show_associations`, `permitted_create_associations` and `permitted_update_associations`, which can be used to get the permitted associations for each type of action. 

The rest of the selector helpers can be found in the [Helper Methods Wiki page](https://github.com/StairwayB/pundit_roles/wiki/Helper-methods).