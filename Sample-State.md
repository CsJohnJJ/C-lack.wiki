    {
     entities: {
         users: {
             1: {
                    id: 1,
                    username: "john",
                    email: "john@test.com",
                    channelIds: [1,2,3],
                    messageIds: [1,2,3],
                    directMessageIds: [1, 2, 3]
             },
             2: {
                    id: 2,
                    username: "ruby",
                    email: "ruby@ruby.com",
                    channelIds: [2,7],
                    messageIds: [4,5,7],
                    directMessageIds: [1, 2, 3]
             },
         }
        messages: {
            11: {
                id: 11,
                body: "Struggle is real",
                authorId: 1,
                channelId: 1,
                messageableId: 1,
                parentId: 1,
                replyId: [1, 2, 3, 4]
            },
            12: {
                id: 12,
                body: "I'm your first language",
                authorId: 2,
                messageableId: 1
                parentId: 1,
                replyId: [1, 2, 3, 4]
            },
            13: {
                id: 13,
                body: "First Comment",
                authorId: 1,
                messageableId: 2
                parentId: 1,
                replyId: [1, 2, 3, 4]
            },

        },
        channels: {
            1: {
                id: 1,
                name: "general",
                description: "This is the general channel",
                adminId: 1,
                isPrivate: false,
                memberIds: [11, 3],
                messageIds: [3, 4, 45, 13, 92]
            },
            2: {
                id: 2,
                name: "2019-11-18-ny",
                description: "Welcome to App Academy. This is 11/18 NY cohort space"
                adminId: 1,
                isPrivate: false,
                memberIds: [1, 2, 5, 10],
                messageIds: [12, 14, 35]
            },

        },
       directMessages: {
            3: {
                id: 3,
                memberIds: [4, 1],
                messageIds: [41, 52, 56,92]
            },
            10: {
                id: 10,
                memberIds: [7, 2, 8],
                messageIds: [78, 79, 103]
            },

        },

        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect username/password combination"],
            message: ["Message body cannot be blank"],
            channel: ["Channel name cannot be blank"],
        },
        session: {
            currentUserId: 02042019
        }
     }
    }