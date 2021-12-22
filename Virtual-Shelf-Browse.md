# Virtual Shelf Browse

## Overview

This feature is the scrollable call number-based listing of works in the Cornell library. It's displayed in two locations: the item view page, when applicable, and in an expanded form as an option on the call number browse page.

## PRs

https://github.com/cul-it/blacklight-cornell/pull/1229

https://github.com/cul-it/blacklight-cornell/pull/1276

https://github.com/cul-it/blacklight-cornell/pull/1279

https://github.com/cul-it/blacklight-cornell/pull/1341

https://github.com/cul-it/blacklight-cornell/pull/1346

https://github.com/cul-it/blacklight-cornell/pull/1654

https://github.com/cul-it/blacklight-cornell/pull/1735

### New Components

app/assets/javascripts/virtual-browse.js

app/assets/stylesheets/cornell/_virtual-browse.scss

app/helpers/virtual_browse_helper.rb

app/views/browse/_virtual_browse.html.erb

app/views/catalog/build_carousel.js.erb

app/views/catalog/next_callnumber.js.erb

app/views/catalog/previous_callnumber.js.erb

lib/blacklight_cornell/virtual_browse.rb

Note: there are a number of new png files in the app/assets/images/cornell/virtual-browse directory. These files get used in place of book cover images when those are not available.

### Updated Components

app/assets/stylesheets/cornell/cul-catalog.scss

app/controllers/browse_controller.rb

app/views/browse/_heading_callnumber.html.erb

app/views/browse/index.html.erb

app/views/catalog/_call_number_browse_links.html.erb

config/routes.rb

lib/blacklight_cornell/cornell_catalog.rb

### Process Flow -- Item View Page

### Process Flow -- "Expanded" Callnumber Page