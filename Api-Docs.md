Users

    Get User Profile
        GET /api/users/{user_id}
        Response: { "user_id", "username" "email", "bio", "profile_picture" }

    Update User Profile
        PUT /api/users/{user_id}
        Body: { "bio", "profile_picture" }
        Response: { "user_id", "username" "email", "bio", "profile_picture"}

    Follow User
        POST /api/users/{user_id}/follow
        Response: { "follower_id", "followed_id"}

    Unfollow User
        DELETE /api/users/{user_id}/unfollow
        Response: { "message": "Unfollowed successfully" }


Posts

    Create Post
        POST /api/posts
        Body: { "user_id", "caption", "image_url" }
        Response: { "post_id", "user_id", "caption", "image_url", "created_at" }

    Get User Posts
        GET /api/users/{user_id}/posts
        Response: [{ "post_id", "user_id", "caption", "image_url", "created_at" }]

    Like Post
        POST /api/posts/{post_id}/like
        Response: { "like_id", "post_id", "user_id"}

    Unlike Post
        DELETE /api/posts/{post_id}/unlike
        Response: { "message": "Unliked successful" }

Comments

    Create Comment
        POST /api/posts/{post_id}/comments
        Body: { "user_id", "text" }
        Response: { "comment_id", "post_id", "user_id", "text", "created_at"}

    Get Post Comments
        GET /api/posts/{post_id}/comments
        Response: [{ "comment_id", "post_id", "user_id", "text", "created_at" }]
    
Messages

    Send Message
        POST /api/messages
        Body: { "sender_id", "receiver_id", "text"}
        Response: { "message_id", "sender_id", "receiver_id", "text", "created_at"}

    Get Messages
        GET /api/messages/{user_id}
        Response: [{ "message_id", "sender_id", "receiver_id", "text", "created_at"}]