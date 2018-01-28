## Declaring attributes and associations

* Attributes and associations in this heading are referred to collectively as _options_

### Explicit declaration of options

Options are declared with the `attributes` and `associations` options of the role method.

Valid options for both `:attributes` and `:associations` are `:show`,`:create`,`:update` and `:save` or the implicit options.

### Implicit declaration of options

PunditRoles provides a set of helpers to be able to implicitly declare the options of a role. 

 ---
 
Although this is a possibility, it is _highly recommended_ that you explicitly declare 
attributes for each role, to avoid any issues further in development, like say, an extra 
attribute that is added to a model later down the line. 

---
* **show_all**

    Will be able to view all non-restricted options.
    
    ```ruby
    role :admin,
         attributes: :show_all,
         associations: :show_all
    ```
* **create_all, update_all, save_all**

    Will be able to create, update or save all non-restricted attributes. These options also
    imply that the role will be able to `show_all` options. 
    ```ruby
    role :admin,
         attributes: :save_all,
         associations: :update_all
    ```

* **all**

    Declare on a per-action basis whether the role has access to all options. 
    ```ruby
    role :admin,
          attributes: {
            show: :all,
            save: %i(name username email)
          },
          associations: {
            show: :all
          }

### Restricted options

PunditRoles allows you to define restricted options which will be removed when declaring 
implicitly. By default, only the `:id`, `:created_at`, `:updated_at` attributes are restricted
for `create`,`update` and `save` actions. You may overwrite this behaviour on a per-policy basis: 

```ruby
RESTRICTED_SHOW_ATTRIBUTES = [:attr_one, :attr_two]
```
Or if you want to add to it, instead of overwriting(here, 
the second `RESTRICTED_SHOW_ATTRIBUTES` resolves to the one declared on the parent):
```ruby
RESTRICTED_SHOW_ATTRIBUTES = RESTRICTED_SHOW_ATTRIBUTES + [:attr_one, :attr_two]
```

There are 8 `RESTRICTED_#{action}_#{option_type}` constants in total, where `option_type` refers
to either `ATTRIBUTES` or `ASSOCIATIONS` and `action` refers to `SHOW`, `CREATE`, `UPDATE` or `SAVE`.