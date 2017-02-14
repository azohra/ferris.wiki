Defined elements always evaluate to one of the Watir Element classes, which means all valid HTML tags are supported just as in Watir.
```Ruby
class Foo < Ferris::Core
  element(:foo) { browser.text_element(id: 'foo') }
end
```
```Ruby
$ Foo.new.foo.class
=> Watir::TextField
```
As a result, there are no default actions for any element defined in Ferris. You have to explicitly call `foo.text` or `foo.set 'bar'` if you want to use the element. It also means that you can use any of the various ways that Watir allows you to locate methods without restriction.

Another powerful feature is the ability to get a collection of elements by pluralizing the name of the element type.
```Ruby
class Foo < Ferris::Core
  element(:addresses) { browser.divs(id: 'address') }
end
```
```Ruby
$ Foo.new.addresses.class
=> Watir::DivCollection
```