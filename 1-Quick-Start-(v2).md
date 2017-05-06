Below is a real world example which describes a website under test. It invokes the concepts of SiteObjects, PageObjects, and RegionObjects, along with lots of element definitions. 

You can also catch a glimpse at the various action methods Ferris provides for each of the mentioned object types. 

```Ruby
class Wikipedia < Ferris::Site
  page(:home_page, Pages::Home)
  page(:apple_page, Pages::Apple)
  region(:header, Regions::Header) { browser.div(id: 'mw-head') }
end

module Pages
  class Home < Ferris::Page
    partial_url { '/wiki/Main_Page' }
  end
end


module Pages
  class Apple < Ferris::Page
    partial_url { '/wiki/Apple' }
    page_title { 'Apple - Wikipedia' }

    element(:article_heading) { browser.h1(id: 'firstHeading') }
  end
end


module Regions
  class Header < Ferris::Region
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
c.before(:each) do
  Ferris.browser = Watir::Browser.new :chrome
end

c.after(:each) do
  Ferris.browser.close
end
```

wikipedia_spec.rb
```Ruby
describe 'Wikipedia' do
 let(:wikipedia) { Wikipedia.new(https://en.wikipedia.org') }

  it 'can search' do
    wikipedia.home_page.visit
    wikipedia.header.search('Apple')
    expect(Ferris.browser.title).to eql 'Apple - Wikipedia'
  end

  it 'can check a region is present' do
    wikipedia.home_page.visit
    expect(wikipedia.header.present?).to be_truthy
  end

  it 'can check a page is loaded' do
    wikipedia.home_page.visit
    wikipedia.header.search('Apple')
    expect(wikipedia.apple_page.loaded?).to be_truthy
  end
  
end
```