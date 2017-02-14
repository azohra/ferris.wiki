Site Example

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