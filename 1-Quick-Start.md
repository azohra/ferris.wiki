Ferris has 4 basic components
 1. Site definitions
 2. Region/Page definitions
 3. Element definitions
 4. Action methods for sites/(regions/pages)/elements

```Ruby
module Ferris
  module SiteObject
    class Wikipedia
      base_url("https://www.wikipedia.org")   
      page(:home_page, HomePage)
      page(:apple_page, ApplePage)
    end
  end
end


class HomePage < Ferris::Core
  partial_url           {"/"}
  element(:search_term) { browser.text_field(id: 'searchInput')} 
  element(:submit_btn)  { browser.button(class: 'pure-button-primary-progressive')} 

  def search(input)
    search_term.set input
    submit_btn.click
  end
end

class ApplePage < Ferris::Core
  partial_url(required: true) {"/wiki/Apple"}
  page_title( required: true) {"Apple - Wikipedia"}
  
  element(:article_heading, required: true) { browser.h1(id: 'firstHeading')} 
end
```

Access them in your code like this (RSpec example):

spec_helper.rb
```Ruby
RSpec.configure do |c|
  c.include Ferris::SiteObject
end

c.before(:each) do
  Ferris::Browser.browser = Watir::Browser.new :chrome
end

c.after(:each) do
  Ferris::Browser.browser.close
end
```

wikipedia_spec.rb
```Ruby
describe "Wikipedia Home Page" do
  it 'can search' do
    home_page.visit
    home_page.search('Apple')
    expect(apple_page.loaded?).to be_truthy
  end
end
```