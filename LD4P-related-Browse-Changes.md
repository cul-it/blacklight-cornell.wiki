# LD4P-related Browse Changes

## PRs

https://github.com/cul-it/blacklight-cornell/pull/1741

https://github.com/cul-it/blacklight-cornell/pull/1733

https://github.com/cul-it/blacklight-cornell/pull/1742

https://github.com/cul-it/blacklight-cornell/pull/1745


## Knowledge Panel

This is the popup on the item view page that gets rendered when the "Author info" button gets clicked.

### Components

app/assets/javascripts/pops.js (updated)

app/assets/stylesheets/cornell/_knowledge-panel.scss (new)

app/controllers/kpanel_controller.rb (new)

app/views/catalog/_show_default.html.erb (updated)

app/views/kpanel/panel.html.erb (new)

### Overview

User clicks the "Author info" button, triggering an ajax call to the KnowledgePanelController. That controller uses the author label to do a Solr query against the browse index. The "heading" field is then used when the popup renders. There's another ajax call to get Library of Congress information and then a Wikidata call to see if there's an image or description available for this author. Clicking the "View full info" button on the popup takes the user to the author info browse page.

## Author and Subject Info Browse Page

### Components

app/assets/javascripts/author_browse.js (new)
app/assets/javascripts/retrieve_lcsh.js (new)
app/assets/javascripts/subject_browse.js (new)
app/assets/stylesheets/cornell/_browse-info.scss
app/controllers/browse_controller.rb (updated)
app/helpers/browse_helper.rb (updated)
app/views/browse/_author_info.html.erb (new)
app/views/browse/_other_info.html.erb (new)
app/views/browse/_reference_info.html.erb (new)
app/views/browse/_subject_info.html.erb (new)
app/views/browse/info.html.erb (updated)

### Process Flow

The author and subject info browse pages work similarly though they have some individual components. The Ajax calls are different, so that's why they use different javascript files. They also have different templates because somne of the information displayed is different. They do share some partials, such as the _reference_info.html.erb template. Note that the author info page is accessible either through the knowledge or the "author info" button that appears in the author browse results. The subject info page is only accessible from the subject browse results page.

When the user clicks on the info button, the BrowseController uses either the author or subject label to get the Library of Congress URI for that author or subject. When the browse template gets rendered, the last portion of that URI, which is the local name, is stored as the value in a hidden field. The javascript uses that local name to do an ajax call to Wikidata. This call involves a SPARQL query to get an image and brief description. In the case of authors, the SPARQL query also attempts to get some additional metadata about the author. 

With authors, if there's no image or metadata to display, the page will display the display the catalog metadata. If there is an image or metadata, then the javascript makes a second Ajax call to DBpedia looking to get a description. The page will display this information along with the catalog metadata. The process for subjects is almost the same; however, if there's no Wikidata information to display, that second Ajax call is still made to get the DBpedia description.

The Library Holdings section on the page is built within the BrowseController. In some cases the page will display a "browse by callnumber" link. This is handled by the retrieve_lcsh.js file. That javascript checks to see if there is a Library of Congress classification for the author or subject. If there is, the link gets rendered.

## Data Exclusions

This is code that checks the excludeEntities.yml file to see if external data should be excluded for an author or subject. It can work at a macro level, meaning no external data at all is retreived for a given author or subject; or it can work at a micro level -- do not include a specific property for a given author or subject. The yml file contains detailed comments on how the file needs to be structured.

### Components

app/assets/javascripts/author_browse.js (new)
app/assets/javascripts/subject_browse.js (new)
app/controllers/handle_external_data_controller.rb (new)
app/helpers/external_data_helper.rb (new)
app/views/browse/_author_info.html.erb (new)
app/views/browse/_subject_info.html.erb (new)
public/excludeEntities.yml (new)

### Process Flow

The data exclusion code is invoked when the author and subject info pages get rendered. If there are exclusions, this information is rendered on the page in a hidden field. The same javascript that makes the Wikidata and DBpedia calls will check the contents of this field. If no external data should be retrieved, than only the catalog metadata gets displayed. If a specific property or properties are excluded, the javascript prevents these properties from being rendered.

## Other Changes

Routes were added for the knowledge panel and data exclusion feature.

### Components

config/routes.rb (updated)
