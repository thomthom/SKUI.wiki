Because SketchUp's Ruby API environment is persistent throughout the application session it's more important to clean up your references than when you create a Ruby script that executes only when a webpage loads.

SKUI windows can release it's references so all its objects can be garbage collected using `Window.release!`.

```ruby
load 'examples/example.rb'
window = SKUI::Examples.show
SKUI::Debug.list_objects
```