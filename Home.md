# PunditRoles

[![Gem Version](https://badge.fury.io/rb/pundit_roles.svg)](https://rubygems.org/gems/pundit_roles)
[![Build Status](https://travis-ci.org/StairwayB/pundit_roles.svg?branch=master)](https://travis-ci.org/StairwayB/pundit_roles)
[![Coverage Status](https://coveralls.io/repos/github/StairwayB/pundit_roles/badge.svg?branch=master)](https://coveralls.io/github/StairwayB/pundit_roles?branch=master)
[![Maintainability](https://api.codeclimate.com/v1/badges/030ffce3612160c8e7f0/maintainability)](https://codeclimate.com/github/StairwayB/pundit_roles/maintainability)

PunditRoles is a helper gem which works on top of [Pundit](https://github.com/elabs/pundit)
(if you are not familiar with Pundit, it is recommended you read it's documentation before continuing).
It allows you to extend Pundit's authorization system to include attributes and associations, and provides a couple of
helpers for convenience.

If you are already using Pundit, this should not conflict with any of Pundit's existing functionality. 
You may use Pundit's features as well as the features from this gem interchangeably. There are
some caveats however, see the [Porting over from Pundit](#porting-over-from-pundit).

Please note that this gem is not affiliated with Pundit or it's creators, but it very much
appreciates the work that they did with their great authorization system.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'pundit_roles'
```

Add PunditRoles to your ApplicationController(Pundit is included in PunditRoles, 
so no need to add both)
```ruby
class ApplicationController < ActionController::Base
  include PunditRoles
end
```

And inherit your ApplicationPolicy from Policy::Base
```ruby
class ApplicationPolicy < Policy::Base
end
```

### Guide to using PunditRoles:
1. [The basics](https://github.com/StairwayB/pundit_roles/wiki/The-Basics)
2. [Defining roles](https://github.com/StairwayB/pundit_roles/wiki/Defining-roles)
3. [Declaring attributes and associations](https://github.com/StairwayB/pundit_roles/wiki/Declaring-attributes-and-associations)
4. [The Guest role](https://github.com/StairwayB/pundit_roles/wiki/The-Guest-role)
5. [Defining scopes for roles](https://github.com/StairwayB/pundit_roles/wiki/Defining-scopes-for-roles)
6. [Authorizing associations](https://github.com/StairwayB/pundit_roles/wiki/Authorizing-Associations)
7. [Strong Parameters](https://github.com/StairwayB/pundit_roles/wiki/Strong-parameters)
8. [Helper methods](https://github.com/StairwayB/pundit_roles/wiki/Helper-methods)

### Porting over from Pundit
If you're already using Pundit, this gem should not conflict with any existing functionality. However, there
are a couple of things to watch out for: 
* PunditRoles uses `@resouce` instead of `@record` in the Policy. This change was made, to reflect the
fact that the Policy can have scopes as well as records passed to it.
* PunditRoles uses the bang methods `authorize!` and `policy_scope!`, instead of `authorize` and `policy_scope`.
* PunditRoles does not use the `Scope` class of Pundit, but it is included in `Policy::Base` so you may use
that as well, if you so choose.