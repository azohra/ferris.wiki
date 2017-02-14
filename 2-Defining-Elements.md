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

Ferris provides 2 mechanisms for defining elements based on other elements (sections/regions). 

### Through Watir directly. 

Replace browser with the name of the element you want to use as your parent element.
```Ruby
class Foo < Ferris::Core
  element(:parent) { browser.div(id: 'foo') }
  element(:child) { parent.text_element(id: 'bar') }
end
```

Thanks to blocks, you can also pass in information dynamically when desired.
```Ruby
class Foo < Ferris::Core
  element(:foo) { |index| browser.div(class: 'foo', index: index) }
end
```
This allows you to access different elements by passing in parameters along with the name of the element. So `Foo.new.foo(0)` will return the first div element that has a class 'foo', etc.

### Via Ferris Regions
In this approach, you define a method called **region** which takes a name, class, and a block. The element/elements 

#### Singular Region
```Ruby
class MyPage < Ferris::Core
  region(:header, MyHeader) { browser.div(id: 'head') }
end

class MyHeader < Ferris::Core
  element(:username) { root.div(id: 'user') }
  element(:logout_btn) { root.button(id: 'button') }
end

# Usage
page = MyPage.new
page.header.logout_btn.click
```

#### Plural Regions
```Ruby
class MyPage < Ferris::Core
  region(:faqs, MyFaqs) { browser.divs(id: 'faq') }
end

class MyFaqs < Ferris::Core
  element(:question) { root.div(id: 'q') }
  element(:answer) { root.button(id: 'a') }

  def has_a_question?
    question.present?
  end

  def has_an_answer?
    question.present?
  end

end

# Usage
page = MyPage.new
page.faqs.size                            # returns number of faqs which exist in the DOM
page.faqs.each {|faq| puts faq.question } # outputs question for each faq
page.faqs.map(&:present?).all?            # returns true if all faqs are visible

# Very cool RSpec usage
expect(page.faqs).to all(have_a_question)
expect(page.faqs).to all(have_an_answer)
```



