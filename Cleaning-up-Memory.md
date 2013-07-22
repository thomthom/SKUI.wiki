Because SketchUp's Ruby API environment is persistent throughout the application session it's more important to clean up your references than when you create a Ruby script that executes only when a webpage loads.

SKUI windows can release it's references so all its objects can be garbage collected using `Window.release!`.

Note that once `#release!` has been invoked for a control or window it cannot be reused. If `Window.release` is invoked on an open window the window will be closed.

```ruby
load 'examples/example.rb'
window = SKUI::Examples.show
SKUI::Debug.list_objects

============================================================
 ObjectSpace References
============================================================
 UI::WebDialog        : 0
 SKUI::Window         : 0
 SKUI::Base           : 0
 SKUI::Control        : 0
 SKUI::Button         : 0
 SKUI::Checkbox       : 0
 SKUI::Container      : 0
 SKUI::Groupbox       : 0
 SKUI::Image          : 0
 SKUI::Label          : 0
 SKUI::Listbox        : 0
 SKUI::RadioButton    : 0
 SKUI::Textbox        : 0
 SKUI::Bridge         : 0
 SKUI::Font           : 0
 SKUI::JSON           : 0
 SKUI::Rect           : 0
============================================================

# <snip>Loading examples/example.rb</snip>

window = SKUI::Examples.show
# => <SKUI::Window:0x9a57964>
">> Dialog Ready"

SKUI::Debug.list_objects

============================================================
 ObjectSpace References
============================================================
 UI::WebDialog        : 2
 SKUI::Window         : 1
 SKUI::Base           : 22
 SKUI::Control        : 21
 SKUI::Button         : 3
 SKUI::Checkbox       : 7
 SKUI::Container      : 4
 SKUI::Groupbox       : 3
 SKUI::Image          : 1
 SKUI::Label          : 2
 SKUI::Listbox        : 2
 SKUI::RadioButton    : 6
 SKUI::Textbox        : 2
 SKUI::Bridge         : 1
 SKUI::Font           : 1
 SKUI::JSON           : 24
 SKUI::Rect           : 21
============================================================

window = window.release!
# => nil

GC.start
# => nil

SKUI::Debug.list_objects

============================================================
 ObjectSpace References
============================================================
 UI::WebDialog        : 0
 SKUI::Window         : 0
 SKUI::Base           : 0
 SKUI::Control        : 0
 SKUI::Button         : 0
 SKUI::Checkbox       : 0
 SKUI::Container      : 0
 SKUI::Groupbox       : 0
 SKUI::Image          : 0
 SKUI::Label          : 0
 SKUI::Listbox        : 0
 SKUI::RadioButton    : 0
 SKUI::Textbox        : 0
 SKUI::Bridge         : 0
 SKUI::Font           : 0
 SKUI::JSON           : 0
 SKUI::Rect           : 0
============================================================

```