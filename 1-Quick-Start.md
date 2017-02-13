Ferris has 4 basic components
 1. Site definitions
 2. Region/Page definitions
 3. Element definitions
 4. Action methods for sites/(regions/pages)/elements

```Ruby
module Ferris
  module SiteObject
    class Google
      base_url("https://www.google.ca")   
      page(:home, HomePage)
      page(:search_results, SearchResultsPage)
    end
  end
end


class HomePage < Ferris::Core
  partial_url("/")
  element(:search_term) { browser.text_field(id: 'q')} 
  element(:submit_btn)  { browser.button(name: 'btnK')} 

  def search(input)
    search_term.set input
    submit_btn.click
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
    before_example($session)
  end
```

google_search.rb
```Ruby
describe "Google Home Page" do

  it 'can search' do
    WatirDrops::PageObject.browser = Watir::Browser.new
    login_page = LoginPage.visit
    login_page.login(username: 'Jonny',
                     password: 'Appleseed')
    expect(login_page.submit_login).to not be_present
  end
end
```