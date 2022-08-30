# Documents
Proposed document structures.

## users collection
```js
[{
    uid: "<uid>",
    displayName: "John Horback"
    email: "jhorback@gmail.com",
    photoURL: "<url>",
    providerDisplayName: "John Horback"
    firstLogin: "<date>",
    lastLogin: "<date>",
    permissions: {
        isAuthor: true,
        isSystemAdmin: true
    }
}]
```

## documents collection
```js
[{
    // combined doctype and pid
    // e.g. doc:home, album/june-overcast
    uid: "album:june-overcast",

    // doc|song|album|poem|etc.
    doctype: "album",

    // a tokenized version of the Title
    pid: "june-overcast",

    title: "June Overcast",

    showTitle: true,

    subtitle: "",

    showSubtitle: true,

    // need to define
    // how this works with storage
    thumb: {
        photoURL: "",
        useSubtitleAsDescription: true,
        description: ""
    },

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
        rootDocument: {
            uid: "doc:home",
            doctype: "doc",
            pid: "home",
            documentRef: "docs/doc:home"            
        }
    }
}
```

