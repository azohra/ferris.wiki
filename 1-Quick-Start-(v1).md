Below is a real world example which describes a website under test. It invokes the concepts of SiteObjects, PageObjects, and RegionObjects, along with lots of element definitions. 

You can also catch a glimpse at the various action methods Ferris provides for each of the mentioned object types. 

```Ruby
module Ferris
  module SiteObject
    class Wikipedia
      SiteObject.configure do
        base_url('https://en.wikipedia.org')

        page(:home_page, Pages::Home)
        page(:apple_page, Pages::Apple)

        region(:header, Regions::Header) { browser.div(id: 'mw-head') }
      end
    end
  end
end


module Pages
  class Home < Ferris::Core
    partial_url { '/wiki/Main_Page' }
  end
end


module Pages
  class Apple < Ferris::Core
    partial_url(required: true) { '/wiki/Apple' }
    page_title(required: true) { 'Apple - Wikipedia' }

    element(:article_heading, required: true) { browser.h1(id: 'firstHeading') }
  end
end


module Regions
  class Header < Ferris::Core
    element(:search_term) { root.text_field(id: 'searchInput') }
    element(:submit_btn)  { root.button(name: 'go') }

    def search(input)
      search_term.set input
      submit_btn.click
    end
  end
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
describe 'Wikipedia' do
  it 'can search' do
    home_page.visit
    header.search('Apple')
    expect(Ferris::Browser.browser.title).to eql 'Apple - Wikipedia'
  end

  it 'can check a region is present' do
    home_page.visit
    expect(header.present?).to be_truthy
  end

  it 'can check a page is loaded' do
    home_page.visit
    header.search('Apple')
    expect(apple_page.loaded?).to be_truthy
  end
  
end
```