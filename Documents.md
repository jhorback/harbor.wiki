# Documents
Proposed document structures.

## users collection
```js
[{
    uid: "<uid>", // from provider
    displayName: "John Horback", // from provider
    email: "jhorback@gmail.com", // from provider
    photoURL: "<url>", // from provider
    firstLogin: "<date>",
    lastLogin: "<date>",
    role: "USER_ADMIN|AUTHOR|SITE_ADMIN|NONE"
}]
```

## documents collection
```js
[{
    // combined doctype and pid
    // e.g. doc:home, album:june-overcast
    uid: "album:june-overcast",

    // doc|song|album|poem|etc.
    docType: "album",

    // a tokenized version of the Title
    pid: "june-overcast",

    title: "June Overcast",

    showTitle: true,

    subtitle: "",

    showSubtitle: true,

    thumbUrl: "",
    thumbDescription: "",
    useSubtitleAsThumbDescription: true,

    dateCreated: "<date>",
    dateUpdated: "<date>",
    author: {
        userRef: "users/<uid>",
        displayName: "John Horback",
        photoURL: "<url>"
    }
}]
```

## media collection
This is just a guess until research is done on this.
```js
[{
    uid: "<uid>",
    dateUploaded: "<date>",
    owner: {
        userRef: "users/<uid>"
    },
    type: "image|audio",
    name: "",
    description: "",
    // for audio
    audioURL: "",
    // for image
    smallURL: "",
    mediumURL: "",
    largeURL: ""
}]
```

## system
```js
{
    app: {
        homePage: {
            uid: "doc:home",
            docType: "doc",
            pid: "home",
            documentRef: "docs/doc:home"            
        }
    }
}
```

