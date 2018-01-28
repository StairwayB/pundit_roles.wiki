## Strong params

PunditRoles makes it easy to handle role-based strong params:

```ruby
def create
  authorize! User # you will need to authorize the model first, in order to get the permitted attributes
  @user = User.new(create_params)
  if @user.save!
    render jsonapi: @user, fields: {users: permitted_show_attributes}
  end
end

def update

end

private
  
def create_params
  params.require(:users).permit(permitted_create_attributes)
end

def update_params
  params.require(:users).permit(permitted_update_attributes)
end
```