Feature flags allow us to enable/disable features on the site.

### Adding a feature flag
To add a feature flag, use this code:

```ruby
Feature.enabled?(:my_feature)
```

When this code is executed, a new feature will be added to Flipper, the library we use for feature flags. The feature will be disabled by default.

### Using Feature flags

Feature flags can be used anywhere, but you'll find yourself mostly using them in controllers and views.

Controller example:

```ruby
class MyController < ApplicationController
  def show
   if Feature.enabled?(:my_feature)
     # do something
   else
     redirect_to home_path, notice: "Feature not enabled"
   end
end
```

View example:
```erb
<% if Feature.enabled?(:my_feature) do %>
  <p>My feature is enabled!</p>
<% end %>
```

### Enabling/Disabling
As mentioned previously, feature flags are disabled by default. You need to manually enable them though the admin section of the site.

On your local environment, do the following:
1. Log in using our dummy admin account
    - email: tester@odin.com
    - password: password
2. Visit http://localhost:3000/admin
3. Hover over the user icon in the top right hand corner of the navbar and click "FEATURE FLAGS" on the dropdown that appears
4. Click the "Add feature" button
5. In the input, enter the same name as you used for the feature in the code and click "Add feature".
   - Given `Feature.enabled?(:my_feature)`
   - Enter "my_feature"

From here, you have a couple of options...

### Enabling the feature for everyone

Clicking "Fully enable" will enable the feature for everyone on the site

<img width="620" alt="Screenshot 2024-05-21 at 18 28 51" src="https://github.com/TheOdinProject/theodinproject/assets/7963776/d8419952-b39f-4051-b17e-44eb4bbeb90d">

After it is fully enabled, you can toggle it off again at any point:

<img width="645" alt="Screenshot 2024-05-21 at 18 30 17" src="https://github.com/TheOdinProject/theodinproject/assets/7963776/64746eb5-44a5-4186-9f5a-aad43985bd03">


### Enabling the feature for a percentage of users
If you want to roll your feature out slowly to gauge feedback without affecting everyone on the site. You can enable it for a percentage of users using "Enabled for X% of actors".

<img width="612" alt="Screenshot 2024-05-21 at 18 32 06" src="https://github.com/TheOdinProject/theodinproject/assets/7963776/b9ca1361-d62c-4fe4-b21e-6a640b5dbb3f">

