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
    // combined documentType and pid
    // e.g. doc:home, album/june-overcast
    uid: "album:june-overcast",

    // doc|song|album|poem|etc.
    documentType: "album",

    // a tokenized version of the Title
    pid: "june-overcast",

    title: "June Overcast",

    // need to define
    // how this works with storage
    thumb: {
        description: ""
    },

    author: {
        userRef: "users/<uid>",
        displayName: "John Horback",
        photoURL: "<url>"
    }
}]
```

## system
```js
{
    app: {
        rootDocument: {
            uid: "doc:home",
            documentType: "doc",
            documentRef: "docs/doc:home"            
        }
    }
}
```

