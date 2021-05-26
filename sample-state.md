``` javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "nateluu@gmail.com",
                username: "supernate28",
                server_id: [1,2,4]
            },
            33: {
                id: 33,
                email: "david@gmail.com",
                username: "dalc2391",
                server_id: [1]
            },
            42: {
                id: 42,
                email: "awovon29@gmail.com",
                username: "delux924",
                server_id: [3,4]
            }
        },

        messages: {
            35: {       
                id: 35,
                body: "hello!",
                channel_id: 1,
                author_id: 3
            },
            61: {       
                id: 61,
                body: "hey!",
                channel_id: 12,
                author_id: 35
            },
            93: {       
                id: 93,
                body: "bye!",
                channel_id: 8,
                author_id: 31
            },
        },
        channels: {
          1: {
            id: 1,
            name: "code_help",
            server_id: 3
          },
          2: {
            id: 2,
            name: "memes",
            server_id: 5
          },
          5: {
            id: 5,
            name: "code-snippets",
            server_id: 7
          },
        },
        servers: {
          4: {
            id: 1,
            name: "aA Discord",
            description: "discord for aA"
          },
          7: {
            id: 7,
            name: "Memes",
            description: "Funny meme"
          }
        },
        reactions: {
          1: {
            id: 1,
            type: "laughing",
            reactor_id: 2,
            message_id: 4,
          },
          6: {
            id: 6,
            type: "sad",
            reactor_id: 2,
            message_id: 4,
          },
          2: {
            id: 2,
            type: "happy",
            reactor_id: 3,
            message_id: 5,
          },
        },
        
    ui: {
        loading: true/false
    },

    errors: {
        login: ["Incorrect email or password. Try again."],
        productForm: ["Name/description/price cannot be blank."],
        reviewForm: ["Review cannot be blank. Rating is required."]
    },

    session: { currentUserId: 1 }
}
```