# Notes for Initial Strategy


## Initial Document Types
* Document (doc/docs) - Allows all document types to be added
* Album (album/albums) - Text (text), Album Art (Image), Release Date (custom), Songs (song-list)
* Song (song/songs) - Description (text), Audio (audio), Lyrics (text), Release Date (custom)
* Poetry (poetry/poetry)
* Poem (poem/poems) - Image (image), Poem (text)



## Initial Document Content Types
* Text
* Image
* Audio - 
* Grid (thumb views of a collection of document links)
* Song - link to song document
* SongList - links to a list of songs



## Routing

### Administration Pages
* /users
* /about - release information - change md


### Document Routing
The document type will determine the element to add, then the uid will be provided for the instance to load.
* /songs/{pid}
* /docs/{pid}
* /albums/{pid}
* /poetry/{pid}
* /poems/{pid}


## Document Standard Fields
* uid - combined documentType and pid, e.g. doc/home, album/june-overcast
* documentType - doc|song|album|poem|etc.
* pid - a tokenized version of the Title
* title
* thumb (support multiple sizes?)
* thumbDescription (thumbNote)

## Potential Features
* Set thumb - any image in a document could be set as the thumb






