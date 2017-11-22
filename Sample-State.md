Sample state:

```javascript
{
  entities: {
    notebooks: {
      1: {
        id: 1,
        title: "the great notebook",
        noteIds: [1, 2, 3],
        shortcutId: 1,
      },
      2: {
        id: 2,
        title: "the lesser notebook",
        noteIds: [4],
        shortcutId: null
      }
    },
    notes: {
      1: {
        id: 1,
        title: "first note",
        contents: noteObject1,
          //unsure of how note contents will be stored;
          //will be using QuillJS
        notebookId: 1,
        tagIds: [],
        shortcutId: 2,
        trashBoolean: false
      },
      2: {
        id: 2,
        title: "second note",
        contents: noteObject2,
        notebookId: 1,
        tagIds: [1],
        shortcutId: null,
        trashBoolean: false
      },
      3: {
        id: 3,
        title: "third note",
        contents: noteObject3,
        notebookId: 1,
        tagIds: [1, 2],
        shortcutId: null,
        trashBoolean: false
      },
      4: {
        id: 4,
        title: "first note",
        contents: noteObject4,
        notebookId: 2,
        tagIds: [],
        shortcutId: 4,
        trashBoolean: false
      },
    },
    tags: {
      1: {
        id: 1,
        title: "lyrics"
      }
      2: {
        id: 2,
        title: "finished songs"
      }
    },
    shortcuts: {
      1: {
        id: 1,
        shortcuttableType: "notebook",
        shortcuttableId: 1
      },
      2: {
        id: 2,
        shortcuttableType: "note",
        shortcuttableId: 1
      },
      3: {
        id: 3,
        shortcuttableType: "note",
        shortcuttableId: 4
      }
    },
    trash: {
      noteIds: [],
      count: 0
    }
  },
  ui: {
    loadingBoolean: false,
    splashNavType: undefined,
    navShown: "notebooks"
  },
  errors: {
    sessionErrors: []
  },
  session: {
    currentUser: {
      id: 9,
      email: "email123@gmail.com",
      username: "username123",
      imgUrl: "sample_url"
    }
  }
}
```