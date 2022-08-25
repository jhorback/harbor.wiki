# Tasks Breakdown

## Expected Elements
For naming and categorization purposes
* app/hb-about-page
* app/hb-profile-page
* app/hb-profile-docs-tab
* app/hb-profile-content-tab
* app/hb-profile-users-tab
* app/hb-profile-admin-tab

### Folders
* app - application pages
* common - common components
* layout - common layout components
* documents
* content




### Suffixes
* -page suffix is for pages
* -tab is for tab content?
* -doc is for document types
* -content is for content types





## Order of Development
* hb-doc
* Edit document mode
  * Can change the subtitle but not the title (separate feature since it could mess up linking)
  * Should show title, subtitle, and visibility settings for each
  * Document edit mode toggle
  * Is Visible switch in section below the document (will also house the thumbnail)
  * Document visibility behavior - hide from searches, if navigating to a private document, it would be a 404? Any linked documents will appear without linking to the document but they would remain visible in the parent document.
* hb-text-content
* hb-image-content
  * Need research on file storage on how this works
* Thumbnails (hb-doc-settings?)
  * In the document settings, shows the thumbnail.
  * Clicking it shows a dialog with the thumbnail and then of all images in the document.
  * Selecting the image will change the thumbnail.
  * Thumbnail description can be text or an option to use the subtitle.



## Content Types
* Text (hb-text-content)
* Image (hb-image-content)
* Grid (thumb views of a collection of document links)
* Audio (hb-audio-content)
* SongLink - link to song document; may have different display settings
* SongList - links to a list of songs
* YouTube (hb-youtube-content)
* YouTubeList (hb-youtube-list-content)


## Document Types
* Document (hb-doc - doc/docs) - Allows all document types to be added
* Album (hb-album-doc - album/albums) - Text (text), Album Art (Image), Release Date (custom), Songs (song-list)
* Song (hb-song-doc - song/songs) - Description (text), Audio (audio), Lyrics (text), Release Date (custom)
* Poetry (hb-poetry-doc - poetry/poetry) - Description, Poem(s)
* Poem (hb-poem-doc - poem/poems) - Image (image), Poem (text)



## Image Content Type (hb-image-content)
On hover, provides tools for
    Size: small, medium, large
    Set as thumbnail




## Audio Content Type
Just audio and audio player - no image association.

## Site Search
Provides filters for:
* text search
* type
* author

Sort by new->old old->new


## Account Documents
Provides filters for:
* text search
* type
* author (if site admin)

Sort by new->old old->new

## Account Content
Provides filters for:
* text search
* type
* author (if site admin)

Sort by new->old old->new


## Other Features
* About Page - contains version and changelog.md
* Light/Dark theme switch
* Publish to different domains
  * Themes
  * Site Name
  * How to publish?
