```ruby
entities: {
    videos: {
        1: {
            id: 1,
            title: "First MeTube video!",
            user_id: 1,
            like_ids: [2,5,7,11,27],
            comment_ids: [1, 7, 11],
            created_at: "December 10, 2019 at 7:36 AM"
        }
    },
    users: {
        1: {
            id: 1,
            username: "Sergey",
            password_digest: "hunter2",
            session_token: "sdlfJ343flksjd0",
            video_ids: [1],
            comment_ids: [3, 7, 10, 12],
            created_at: "December 7, 2019 at 3:33 PM"
        }
    },
    likes: {
        5: {
            id: 5,
            dislike: false,
            likeable_type: "video",
            likeable_id: 1,
            created_at: "December 10, 2019 at 9:12 AM"
        },
        8: {
            id: 8,
            dislike: true,
            likeable_type: "comment",
            likeable_id: 7,
            created_at: "December 10, 2019 at 10:27 AM"
        }
    },
    comments: {
        7: {
            id: 7,
            body: "I'm commenting on my own video! >:)",
            author_id: 1,
            video_id: 1,
            like_ids: [8],
            created_at: "December 10, 2019 at 9:14 AM"
        }
    }
},
session: { 
    currentUserId: 1
},
errors: {
    login: "User must be logged in to comment",
    commentForm: "Comment can not be blan
}
```