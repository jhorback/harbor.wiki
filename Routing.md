# Routing



## Administration Pages
* /profile -> /profile/docs
  * /profile/docs
  * /profile/content
  * /profile/users
  * /profile/admin
* /about - release information - change md
* /search



## Document Routing
The document type will determine the element to add, then the uid will be provided for the instance to load.
* /songs/{pid}
* /docs/{pid}
* /albums/{pid}
* /poetry/{pid}
* /poems/{pid}



## Home Page
**In hb-app**
```html
<domx-route
  pattern="/"
  element="hb-home"
></domx-route>
<domx-route
  pattern="/about"
  element="hb-about-page"
></domx-route>
<domx-route
  pattern="/profile"
  element="hb-profile-page"
></domx-route>
<domx-route
  pattern="/docs/:pid"
  element="hb-doc-page"
></domx-route>
<domx-route
  pattern="/songs/:pid"
  element="hb-song-page"
></domx-route>
<domx-route
  pattern="/albums/:pid"
  element="hb-album-page"
></domx-route>
```