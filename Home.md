# Notes for Initial Strategy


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
### hb-home
This element looks to see what the home page is and
adds the element accordingly.
Example given this root document:
```js
{
    rootDocument: {
        uid: "doc:home",
        doctype: "doc",
        pid: "home",
        documentRef: "docs/doc:home"            
    }
}
```
This element will be added.
```html
<hb-docs-page pid="home"></hb-docs-page>
```
Habor will be seeded with the rootDocument set to doc:home and a starter home document.
Harbor will enforce that the home page exists and cannot be deleted.



## Domain
The domain will live in a domain folder with modules that implement interfaces.

Each module will export itself and it's interface.

Each module can pair with a "mock" module that implements the same interface.

Modules can be registered to the DependencyContainer to switch out which implementation to use.

**Expected Modules**
RESEARCH FIREBASE:
Create a Firebase.md document with notes on:
* Initializing an app
* Getting a firebase DB
* Authenticating
* File storage



### Data Elements
Data elements will reside where they most make sense. For instance, the
hb-user-menu-data element will exist near the hb-user-menu element.


**Expected Data Elements**
* app/hb-session-data - contains information on the logged-in user









## Routing

### Administration Pages
* /profile -> /profile/docs
  * /profile/docs
  * /profile/content
  * /profile/users
  * /profile/admin
* /about - release information - change md
* /search

### Document Routing
The document type will determine the element to add, then the uid will be provided for the instance to load.
* /songs/{pid}
* /docs/{pid}
* /albums/{pid}
* /poetry/{pid}
* /poems/{pid}







