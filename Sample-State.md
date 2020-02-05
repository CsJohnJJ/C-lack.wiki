    {
     entities: {
         users: {
             1: {
                    id: 1,
                    username: "john",
                    email: "john@test.com",
                    channel_ids: [1,2,3],
                    message_ids: [1,2,3]
             },
             2: {
                    id: 2,
                    username: "ruby",
                    email: "ruby@ruby.com",
                    channel_ids: [2,7],
                    message_ids: [4,5,7],
             },
         }
        messages: {
            11: {
                id: 11,
                body: "Struggle is real",
                author_id: 1,
                channel_id: 1
            },
            12: {
                id: 12,
                body: "I'm your first language",
                author_id: 2,
                channel_id: 1
            },
            13: {
                id: 13,
                body: "First Comment",
                author_id: 1,
                channel_id: 2
            },

        },
        channels: {
            1: {
                id: 1,
                name: "general",
                description: "This is the general channel",
                creator_id: 1,
                is_private: false,
                member_ids: [11, 3],
                message_ids: [3, 4, 45, 13, 92]
            },
            2: {
                id: 2,
                name: "2019-11-18-ny",
                description: "Welcome to App Academy. This is 11/18 NY cohort space"
                creator_id: 1,
                is_private: false,
                member_ids: [1, 2, 5, 10],
                message_ids: [12, 14, 35]
            },

        },
       direct_messages: {
            3: {
                id: 3,
                member_ids: [4, 1],
                message_ids: [41, 52, 56,92]
            },
            10: {
                id: 10,
                member_ids: [7, 2, 8],
                message_ids: [78, 79, 103]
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