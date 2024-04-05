    Users

    Get User Profile
    GET /api/users/{user_id}
    Response Body:
    {
    "user_id": 1,
    "username": "Demo",
    "email": "demo@user.io",
    "bio": "User bio",
    "profile_picture": "profile_picture_url"
    }
    Error Responses:
    404 Not Found: User not found

    Update User Profile
    PUT /api/users/{user_id}
    Request Body:
    {
    "bio": "Updated bio",
    "profile_picture": "updated_profile_picture_url"
    }
    Response Body:
    {
    "user_id": 1,
    "username": "Demo",
    "email": "demo@user.io",
    "bio": "Updated bio",
    "profile_picture": "updated_profile_picture_url"
    }
    Error Responses:
    400 Bad Request: Missing fields or validation errors
    404 Not Found: User not found

    Posts

    Create Post
    POST /api/posts
    Request Body:
    {
    "user_id": 1,
    "caption": "Post caption",
    "image_url": "post_image_url"
    }
    Response Body:
    {
    "post_id": 1,
    "user_id": 1,
    "caption": "Post caption",
    "image_url": "post_image_url",
    "created_at": "timestamp"
    }
    Error Responses:
    400 Bad Request: Missing fields or validation errors
    401 Unauthorized: User not authenticated

    Get User Posts
    GET /api/users/{user_id}/posts
    Response Body:
    [
    {
        "post_id": 1,
        "user_id": 1,
        "caption": "Post caption",
        "image_url": "post_image_url",
        "created_at": "timestamp"
    }
    ]
    Error Responses:
    404 Not Found: User not found

    Like Post
    POST /api/posts/{post_id}/like
    Response Body:
    {
    "like_id": 1,
    "post_id": 1,
    "user_id": 1
    }
    Error Responses:
    400 Bad Request: Missing fields or validation errors
    401 Unauthorized: User not authenticated
    404 Not Found: Post not found

    Unlike Post
    DELETE /api/posts/{post_id}/unlike
    Response Body:
    {
    "message": "Unliked successfully"
    }
    Error Responses:
    401 Unauthorized: User not authenticated
    404 Not Found: Post not found

    Comments

    Create Comment
    POST /api/posts/{post_id}/comments
    Request Body:
    {
    "user_id": 1,
    "text": "Comment text"
    }
    Response Body:
    {
    "comment_id": 1,
    "post_id": 1,
    "user_id": 1,
    "text": "Comment text",
    "created_at": "timestamp"
    }
    Error Responses:
    400 Bad Request: Missing fields or validation errors
    401 Unauthorized: User not authenticated
    404 Not Found: Post not found

    Get Post Comments
    GET /api/posts/{post_id}/comments
    Response Body:
    [
    {
        "comment_id": 1,
        "post_id": 1,
        "user_id": 1,
        "text": "Comment text",
        "created_at": "timestamp"
    }
    ]
    Error Responses:
    404 Not Found: Post not found

    Messages

    Send Message
    POST /api/messages
    Request Body:
    {
    "sender_id": 1,
    "receiver_id": 2,
    "text": "Message text"
    }
    Response Body:
    {
    "message_id": 1,
    "sender_id": 1,
    "receiver_id": 2,
    "text": "Message text",
    "created_at": "timestamp"
    }
    Error Responses:
    400 Bad Request: Missing fields or validation errors
    401 Unauthorized: User not authenticated

    Get Messages
    GET /api/messages/{user_id}
    Response Body:
    [
    {
        "message_id": 1,
        "sender_id": 1,
        "receiver_id": 2,
        "text": "Message text",
        "created_at": "timestamp"
    }
    ]
    Error Responses:
    401 Unauthorized: User not authenticated
