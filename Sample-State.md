Sample state:

```javascript
    {
      entities: {
        notebooks: {
          1: {
            id: 1,
            title: "the great notebook",
            noteIds: [1, 2, 3],
            shortcutId: 1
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
            contents: 'note_1_url',
            notebookId: 1,
            tagIds: [],
            shortcutId: 2
          },
          2: {
            id: 2,
            title: "second note",
            contents: 'note_2_url',
            notebookId: 1,
            tagIds: [1],
            shortcutId: null
          },
          3: {
            id: 3,
            title: "third note",
            contents: 'note_3_url',
            notebookId: 1,
            tagIds: [1, 2],
            shortcutId: null
          },
          4: {
            id: 4,
            title: "first note",
            contents: 'note_4_url',
            notebookId: 2,
            tagIds: [],
            shortcutId: 4
          },
        },
        tags: {
          1: {
            id: 1,
            title: "lyrics",
            noteIds: [2, 3]
          }
          2: {
            id: 2,
            title: "finished songs",
            noteIds: [3]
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
        }
      },
      ui: {
        loadingBoolean: false
      },
      errors: {
        sessionErrors: []
      },
      session: {
        currentUser: {
          id: 9,
          email: "email123@gmail.com",
          userImage: "sample_url"
        }
      }
    }
```