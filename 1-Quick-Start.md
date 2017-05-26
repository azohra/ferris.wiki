While meta-programming underscores Ferris design, we use it primarily to link Sites to Pages & Regions, rather than to add DSL. Below is a real world example which describes a Wikipedia as if it were under test. It invokes a Ferris::Site, some Ferris::Page's, and a Ferris::Region. 



```Ruby
class Wikipedia < Ferris::Site
  page(  :home_page,  HomePage)
  page(  :apple_page, ApplePage)
  region(:header,     Header)   { browser.div(id: 'mw-head') }

  def ensure_loaded
    header.wait_until(&:present?)
  end
end

class HomePage < Ferris::Page
  partial_url { '/wiki/Main_Page' }
end

class ApplePage < Ferris::Page
  partial_url { '/wiki/Apple' }
  title { 'Apple - Wikipedia' }

  element(:article_heading) { browser.h1(id: 'firstHeading') }
  
  def ensure_loaded
    article_heading.wait_until(&:present?)
  end
end

class Header < Ferris::Region
  element(:search_term) { root.text_field(id: 'searchInput') }
  element(:submit_btn)  { root.button(name: 'go') }

  def search(input)
    search_term.do! input
    submit_btn.click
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
    expect(wikipedia.browser.title).to eql wikipedia.apple_page.title
  end

  it 'can check a region is present' do
    wikipedia.home_page.visit
    expect(wikipedia.header).to be_present
  end  
end
```