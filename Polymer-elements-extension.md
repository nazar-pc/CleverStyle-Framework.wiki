TODO: update to Polymer 1.x examples.
Before getting into details here, make sure you are familiar with [Web Components](http://webcomponents.org/) in general, [Polymer](https://www.polymer-project.org/) itself and with [extending other components](https://www.polymer-project.org/docs/polymer/polymer.html#extending-other-elements) in particular.

Now you should now, that Web Components and well as Polymer elements have possibility to extend other existing elements (native or custom created previously).
The main restriction here is that you can only extend elements that are already exists and can't use their names (obviously, but anyway).

Though, sometimes you may need to extend existing custom element while preserving original name.
For instance, you have module with pages build with Polymer elements and want to change that page. But, obviously, you do not want to edit module to keep updating possibility, consequently, you can't change names of custom elements and thus modify them in convenient way.

Here is when patched Polymer included in CleverStyle CMS helps. In contrast to extending existing elements you can extend element itself (kind of that actually).
Example:
```html
<polymer-element name="test-element" extends="test-element">
    <template></template>
    <script>
        Polymer("test-element", {
            ready : function () {
                this.parent_method();
            }
        });
    </script>
</polymer-element>
<polymer-element name="test-element">
    <template></template>
    <script>
        Polymer("test-element", {
            parent_method : function () {
                alert("I'm your parent!")
            }
        });
    </script>
</polymer-element>
```

Internally, second declaration and extending on it will be renamed to `tmp-test-element1`, which is possible because Polymer is only wrapper and between declarative creation of Polymer element and actually creation of custom element we have space to make necessary modifications.

Also, multiple extending in such way is supported, which is especially useful when leveraging power of [Reverse dependencies](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Components-dependencies-and-conflicts#reverse-dependencies) to patch page elements of other components.
