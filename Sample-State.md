```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "scooby_jrue",
        email: "achen414@gmail.com",
        ownedServersId: [15],
        serverIds: [15, 16]
      },
      2: {
        id: 2,
        username: "faker",
        email: "faker@skt1.com",
        ownedServersId: [],
        serverIds: [15, 16]
      },
      3: {
        id: 3,
        username: "carlos123",
        email: "carlos123@appacademy.com",
        ownedServersId: [16],
        serverIds: [15, 16]
      },
    },
    servers: {
      15: {
        id: 15,
        name: "Chief Beef Salsa",
        ownerId: 1,
        userIds: [1, 2, 3],
        channelIds: [21, 22]
      },
      16: {
        id: 16,
        name: "App Academy",
        ownerId: 3,
        userIds: [1, 2, 3],
        channelIds: [23, 24]
      },
    },
    channels: {
      21: {
        id: 21,
        name: "general discussion",
        serverId: 15,
        messageIds: [100, 101, 102]
      },
      23: {
        id: 23,
        name: "20-04-06-sf",
        serverId: 16,
        messageIds: [200, 201, 202]
      },
    },
    messages: {
      100: {
        id: 100,
        body: "league at 9?",
        authorId: 1,
        channelId: 21
      },
      101: {
        id: 101,
        body: "nah i have to study tonight",
        authorId: 3,
        channelId: 21
      },
      200: {
        id: 200,
        body: "can someone help me with the redux cycle",
        authorId: 1,
        channelId: 23
      },
      201: {
        id: 201,
        body: "sure i can help",
        authorId: 3,
        channelId: 23
      },
      202: {
        id: 202,
        body: "thanks carlos :)",
        authorId: 1,
        channelId: 23
      }
    },
    serverUsers: {
      50: {
        id: 50,
        userId: 1,
        serverId: 15
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1}
}
```