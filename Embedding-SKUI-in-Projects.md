# Embedding SKUI in Projects

Shipping SKUI with your own SketchUp extension without clashing with the shared library version is possible by the use of `SKUI::embed_in` in `embed_skui.rb`.

## Example File Configuration

```
<SketchUp>/Plugins/my_extension.rb
<SketchUp>/Plugins/my_extension/main.rb
<SketchUp>/Plugins/my_extension/SKUI/core.rb
...
```

SKUI is placed in the support folder of your extension from where it lives isolated and be loaded using the following piece of code:

## Example Code

```ruby
# <SketchUp>/Plugins/my_extension/main.rb
module Example
  extension_path = File.dirname( __FILE__ )
  skui_path = File.join( extension_path, 'SKUI' )
  load File.join( skui_path, 'embed_skui.rb' )
  ::SKUI.embed_in( self )
  # SKUI module is now available under Example::SKUI
end
```