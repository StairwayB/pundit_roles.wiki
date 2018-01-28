## Helper methods

This wiki contains a cheat-sheet of useful helper methods and where to find the information returned by the policy(or policies).

```ruby
# returns the permission hash of the primary model
permissions

# returns the formatted attributes for :show, :create and :update, ready to plug-and-play
# the attributes from associated models are included as well, if necessary
attribute_permissions
                      
# returns the permitted associations in the form of [Array] -> [{:posts => {:comments => [:author]}}, :settings]
permitted_associations

# returns the permission hashes of permitted associations, 
# ex: {:posts => {:attributes => {:show => [:text]}, :associations => {:show => [:comments]}}}
association_permissions

# returns the formatted attributes(include that of associations) of a particular type(:show, :create, :update)
permitted_show_attributes
permitted_create_attributes
permitted_update_attributes

# returns the formatted association permissions of a particular type(:show, :create, :update)
permitted_show_associations
permitted_create_associations
permitted_update_associations

# returns the permitted attributes of the primary model
primary_show_attributes
primary_create_attributes
primary_update_attributes

# returns the permitted associations of the primary model
primary_show_associations
primary_create_associations
primary_update_associations

# return the permitted attributes of only the associations, not formatted
association_show_attributes 
association_create_attributes
association_update_attributes

# return the permitted associations of only the associations, not formatted
association_show_associations
association_create_associations
association_update_associations
```

### Available instance variables

```ruby
# the class of the primary resource and the current query
@pundit_current_options{:primary_resource => Class, :current_query => String}

# the permission hash of the primary model
@pundit_primary_permissions

# the formatted attributes for :show, :create and :update, ready to plug-and-play
# the attributes from associated models are included as well, if necessary
@pundit_attribute_lists{:show => Hash, :create => Hash, :update => Hash}

# contains the permission hashes of the associated models, the keys are the model identifiers(class.name.to_sym)
@pundit_permission_table

# contains the associations permitted by type, format is that of an array of Symbols and Hashes.
@pundit_permitted_associations{:show => Array, :create => Array, :update => 
```