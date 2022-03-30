# Introduction
Squawker provides a number of RESTful APIs for different objects across the website.

## Authors
Endpoint: `api/authors`
### GET api/authors
#### `200 Success`
##### Example response
```
{
    "type": "authors",
    "items": [
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/authors/a3f196c9",
            "host": "http://127.0.0.1:8000/",
            "displayName": "display-user",
            "url": "http://127.0.0.1:8000/authors/a3f196c9",
            "github": "",
            "profileImage": "3.svg",
            "birthday": null,
            "email": null,
            "about": null
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/authors/f499c39e",
            "host": "http://127.0.0.1:8000/",
            "displayName": "ngocthao",
            "url": "http://127.0.0.1:8000/authors/f499c39e",
            "github": "hellosusan",
            "profileImage": "3.svg",
            "birthday": null,
            "email": null,
            "about": null
        },
    ]
}
```

## Author
Endpoint: `api/authors/{AUTHOR_ID}/`
### GET api/authors/d76fdde8/
#### `200 Success`
##### Example response
```
{
    "type": "author",
    "id": "http://127.0.0.1:8000/authors/d76fdde8",
    "host": "http://127.0.0.1:8000/",
    "displayName": "Jun",
    "url": "http://127.0.0.1:8000/authors/d76fdde8",
    "github": "HolaClubSandwich",
    "profileImage": "0.svg",
    "birthday": null,
    "email": "junyan4@ualberta.ca",
    "about": "Hi"
}
```

#### `404 Not Found`
```JSON
{
  "detail": "Not Found!"
}
```
### POST api/authors/d76fdde8/
##### Example request
```
{
    "displayName": "HolaClub",
    "github": "HolaClub"
}
```
#### `200 Success`
##### Example response
```
{
    "type": "author",
    "id": "http://127.0.0.1:8000/authors/d76fdde8",
    "host": "http://127.0.0.1:8000/",
    "displayName": "HolaClub",
    "url": "http://127.0.0.1:8000/authors/d76fdde8",
    "github": "HolaClub",
    "profileImage": "0.svg",
    "birthday": null,
    "email": "junyan4@ualberta.ca",
    "about": "Hi"
}
```
#### `400 BAD REQUEST`
##### Example response
```
{
    "detail": "JSON parse error - Expecting ':' delimiter: line 2 column 1 (char 4)"
}
```

#### `401 Unauthorized`
##### Example response
```
{
    "detail": "Current user is not authorized to do this operation"
}
```


## Friends
Endpoint: `api/authors/{AUTHOR_ID}/friends`
### GET api/authors/0e15422b/friends
#### `200 Success`
##### Example response
```
{
    "type": "friends",
    "followers": [
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/authors/2a07b1eb",
            "host": "http://127.0.0.1:8000/",
            "displayName": "user2",
            "url": "http://127.0.0.1:8000/authors/2a07b1eb",
            "github": "",
            "profileImage": "1.svg",
            "birthday": null,
            "email": null,
            "about": null
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/authors/3899cd65",
            "host": "http://127.0.0.1:8000/",
            "displayName": "displayname",
            "url": "http://127.0.0.1:8000/authors/3899cd65",
            "github": "hellosusan",
            "profileImage": "2.svg",
            "birthday": null,
            "email": null,
            "about": ""
        }
    ],
    "followings": [
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/authors/2a07b1eb",
            "host": "http://127.0.0.1:8000/",
            "displayName": "user2",
            "url": "http://127.0.0.1:8000/authors/2a07b1eb",
            "github": "",
            "profileImage": "1.svg",
            "birthday": null,
            "email": null,
            "about": null
        }
    ]
}
```
#### `404 Not Found`
```JSON
{
  "detail": "Not Found!"
}
```

## Friend Requests
Endpoint: `api/friendrequests`
### GET api/friendrequests
#### `200 Success`
##### Example response
```
{
    "type": "follows",
    "items": [
        {
            "id": 1,
            "type": "follow",
            "actor": {
                "type": "author",
                "id": "http://127.0.0.1:8000/authors/2a07b1eb",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/authors/2a07b1eb",
                "github": "",
                "profileImage": "1.svg",
                "birthday": null,
                "email": null,
                "about": null
            },
            "object": {
                "type": "author",
                "id": "http://127.0.0.1:8000/authors/3899cd65",
                "host": "http://127.0.0.1:8000/",
                "displayName": "displayname",
                "url": "http://127.0.0.1:8000/authors/3899cd65",
                "github": "hellosusan",
                "profileImage": "2.svg",
                "birthday": null,
                "email": null,
                "about": ""
            }
        },
        {
            "id": 2,
            "type": "follow",
            "actor": {
                "type": "author",
                "id": "http://127.0.0.1:8000/authors/0e15422b",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user1",
                "url": "http://127.0.0.1:8000/authors/0e15422b",
                "github": "",
                "profileImage": "3.svg",
                "birthday": null,
                "email": null,
                "about": null
            },
            "object": {
                "type": "author",
                "id": "http://127.0.0.1:8000/authors/2a07b1eb",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/authors/2a07b1eb",
                "github": "",
                "profileImage": "1.svg",
                "birthday": null,
                "email": null,
                "about": null
            }
        }
    ]
}
```

### POST api/friendrequests
##### Example request
```
{
    "actor": "2a07b1eb",
    "object": "0e15422b"
}
```
#### `200 Success`
##### Example response
```
{
    "id": 3,
    "type": "follow",
    "actor": {
        "type": "author",
        "id": "http://127.0.0.1:8000/authors/2a07b1eb",
        "host": "http://127.0.0.1:8000/",
        "displayName": "user2",
        "url": "http://127.0.0.1:8000/authors/2a07b1eb",
        "github": "",
        "profileImage": "1.svg",
        "birthday": null,
        "email": null,
        "about": null
    },
    "object": {
        "type": "author",
        "id": "http://127.0.0.1:8000/authors/0e15422b",
        "host": "http://127.0.0.1:8000/",
        "displayName": "user1",
        "url": "http://127.0.0.1:8000/authors/0e15422b",
        "github": "",
        "profileImage": "3.svg",
        "birthday": null,
        "email": null,
        "about": null
    }
}
```

## Post
Endpoint: `api/authors/{AUTHOR_ID}/posts/{POST_ID}`
### GET /authors/023abc45/posts/086abc57
#### `200 Success`
##### Example response
```
{
    "type": "post",
    "author_username": "test2",
    "author_displayName": "test2 user",
    "title": "test post",
    "id": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/",
    "source": "",
    "origin": "",
    "description": "No description",
    "content_type": "text/plain",
    "content": "hello",
    "author":  {
                    "id": "http://127.0.0.1:8000/authors/9c08d862",
                    "type": "author",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "hhaa",
                    "github": "dsfadfsfsd",
                    "profileImage": "1.svg",
                    "url": "http://127.0.0.1:8000/authors/9c08d862"
    },
    "categories": [],
    "published": "2022-02-27T13:48:52.379749-07:00",
    "visibility": "friends",
    "unlisted": true,
    "author_image": "0.svg",
    "image": "/media/87ba4ea1/ori_3448610_d9jaygj3yrc3c6dxbb6mnud3doftcnvx90jevwky_set-of-happy-cartoon-kids-faces.jpg"
    "comments": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/comments",
    "commentsSrc": {
        "type": "comments",
        "size": 2,
        "comments": [
            {
                "type": "comment",
                "author": {
                    "id": "http://127.0.0.1:8000/authors/9c08d862",
                    "type": "author",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "hhaa",
                    "github": "dsfadfsfsd",
                    "profileImage": "1.svg",
                    "url": "http://127.0.0.1:8000/authors/9c08d862"
                },
                "author_displayName": "hhaa",
                "comment": null,
                "contentType": "text/plain",
                "published": "2022-03-03T12:04:57.245920-07:00",
                "id": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/comments/3fe59e16"
            },
            {
                "type": "comment",
                "author": {
                    "id": "http://127.0.0.1:8000/authors/9c08d862",
                    "type": "author",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "hhaa",
                    "github": "dsfadfsfsd",
                    "profileImage": "1.svg",
                    "url": "http://127.0.0.1:8000/authors/9c08d862"
                },
                "author_displayName": "hhaa",
                "comment": "hello",
                "contentType": "text/plain",
                "published": "2022-03-03T01:14:05.095364-07:00",
                "id": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/comments/f091d2b9"
            }
        ]
    }
}

```
### DELETE /authors/023abc45/posts/086abc57
#### `200 Success`
##### Example response
```
{
    'status': 0,
    'detail': 'Post deleted'
}
```
#### `401 Unauthorized`
##### Example response
```
{
     'detail': 'Current user is not authorized to do this operation'
}
```
#### `400 Bad Request`
##### Example response
```
{
     'detail': 'Post Does Not Exist'
}
```
### PUT /authors/023abc45/posts/086abc57
##### Example request body
```
{
            "author_username": "test2",
            "author_displayName": "test2",
            "title": "new title",
            "description": "No description",
            "content_type": "text/plain",
            "content": "new content",
            "author": "60a3c33d",
            "categories": [],
            "visibility": "public",
            "unlisted": false,
            "author_image": "0.svg",
            "image": null
}
```

### POST/authors/023abc45/posts/086abc57
##### Example request body
```
{
            "title": "updated title",
            "content_type": "text/plain",
            "content": "new content",
            "visibility": "public"
}
```



## Author's Posts
Endpoint: `api/authors/{AUTHOR_ID}/posts/`
### GET /api/authors/60a3c33d/posts/
#### `200 Success`
##### Example response
```
{
    "posts": [
        {
            "type": "post",
            "author_username": "test2",
            "author_displayName": "test2",
            "title": "test post",
            "id": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/",
            "source": "",
            "origin": "",
            "description": "No description",
            "content_type": "text/plain",
            "content": "test content",
            "author": {
                            "id": "http://127.0.0.1:8000/authors/9c08d862",
                            "type": "author",
                            "host": "http://127.0.0.1:8000/",
                            "displayName": "hhaa",
                            "github": "dsfadfsfsd",
                            "profileImage": "1.svg",
                            "url": "http://127.0.0.1:8000/authors/9c08d862"
                        },
            "categories": [],
            "published": "2022-02-27T15:02:13.364663-07:00",
            "visibility": "public",
            "unlisted": false,
            "author_image": "0.svg",
            "image": null
            "comments": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/comments",
            "commentsSrc": {
                "type": "comments",
                "size": 1,
                "comments": [
                    {
                        "type": "comment",
                        "author": {
                            "id": "http://127.0.0.1:8000/authors/9c08d862",
                            "type": "author",
                            "host": "http://127.0.0.1:8000/",
                            "displayName": "hhaa",
                            "github": "dsfadfsfsd",
                            "profileImage": "1.svg",
                            "url": "http://127.0.0.1:8000/authors/9c08d862"
                        },
                        "author_displayName": "hhaa",
                        "comment": null,
                        "contentType": "text/plain",
                        "published": "2022-03-03T12:04:57.245920-07:00",
                        "id": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/comments/3fe59e16"
                    },
                ]
            }
        }
   }
}
```
### POST /api/authors/60a3c33d/posts/
##### Example request body
```
{
            "author_username": "test2",
            "author_displayName": "test2",
            "title": "hgfdhdfh",
            "description": "No description",
            "content_type": "text/plain",
            "content": "hghdfghfg",
            "author": "60a3c33d",
            "categories": [],
            "visibility": "public",
            "unlisted": false,
            "author_image": "0.svg",
            "image": null
}
```

## Posts (internal use only)
Endpoint: `api/posts/` or using pagination `api/posts/?page=1`
### GET /api/posts/
#### `200 Success`
##### Example response
```
[
    count: 2
    posts: [    
        {
            "type": "post",
            "author_username": "test1",
            "author_displayName": "test1",
            "title": "friends post test1",
            "id": "62f14c99",
            "source": "",
            "origin": "",
            "description": "No description",
            "content_type": "text/plain",
            "content": "gesdgdf",
            "author": "ac4fa00c",
            "categories": [],
            "published": "2022-02-27T15:50:39.357139-07:00",
            "visibility": "friends",
            "unlisted": false,
            "author_image": "5.svg",
            "image": "/media/62f14c99/ori_3448610_d9jaygj3yrc3c6dxbb6mnud3doftcnvx90jevwky_set-of-happy-cartoon-kids-faces.jpg"
            "comments": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/comments",
            "commentsSrc": {
                "type": "comments",
                "size": 1,
                "comments": [
                    {
                        "type": "comment",
                        "author": {
                            "id": "http://127.0.0.1:8000/authors/9c08d862/9c08d862",
                            "type": "author",
                            "host": "http://127.0.0.1:8000/",
                            "displayName": "hhaa",
                            "github": "dsfadfsfsd",
                            "profileImage": "1.svg",
                            "url": "http://127.0.0.1:8000/authors/9c08d862"
                        },
                        "author_displayName": "hhaa",
                        "comment": null,
                        "contentType": "text/plain",
                        "published": "2022-03-03T12:04:57.245920-07:00",
                        "id": "http://127.0.0.1:8000/api/authors/9c08d862/posts/bf7c3628/comments/3fe59e16"
                    },
                ]
            }
        },
        {
            "type": "post",
            "author_username": "test3",
            "author_displayName": "test3",
            "title": "test3 post",
            "id": "http://127.0.0.1:8000/api/authors/2c5cdb0e/posts/f1747a2f",
            "source": "",
            "origin": "",
            "description": "No description",
            "content_type": "text/plain",
            "content": "this is a test post",
            "author": "e4e20f9c",
            "categories": [],
            "published": "2022-02-27T15:46:56.006193-07:00",
            "visibility": "public",
            "unlisted": false,
            "author_image": "3.svg",
            "image": null
            "comments": "http://127.0.0.1:8000/api/authors/2c5cdb0e/posts/50a6f6dd/comments",
            "commentsSrc": {
                "type": "comments",
                "size": 1,
                "comments": [
                    {
                        "type": "comment",
                        "author": {
                            "id": "http://127.0.0.1:8000/authors/9c08d862",
                            "type": "author",
                            "host": "http://127.0.0.1:8000/",
                            "displayName": "hhaa",
                            "github": "dsfadfsfsd",
                            "profileImage": "1.svg",
                            "url": "http://127.0.0.1:8000/authors/9c08d862"
                        },
                        "author_displayName": "hhaa",
                        "comment": "this is a test comment",
                        "contentType": "text/plain",
                        "published": "2022-03-03T11:07:53.285903-07:00",
                        "id": "http://127.0.0.1:8000/api/authors/2c5cdb0e/posts/50a6f6dd/comments/acca91a7"
                    },
                ]
            }
        }
    ]
}
```



## Image Post
Endpoint: `api/authors/<author_id>/posts/<post_id>/image`
### GET
#### `200 Success` 
**IMPORTANT:** Make sure your client is configured to follow redirects before sending a GET to this endpoint.
The response contains the image attached to the given post.
#### `404 Not Found`
```JSON
{
  "detail": "Post Image Does Not Exist"
}
```

## Comments

Endpoint: `api/authors/{AUTHOR_ID}/posts/{POST_ID}/comments`
### GET api/authors/d76fdde8/posts/c69f85a7/comments
#### `200 Success` 
```
{
    "type": "comments",
    "size": 7,
    "post": "http://127.0.0.1:8000/authors/9c08d862/posts/c69f85a7",
    "id": "http://127.0.0.1:8000/authors/9c08d862/posts/c69f85a7/comments",
    "comments": [
        {
            "type": "comment",
            "author": {
                "id": "http://127.0.0.1:8000/authors/996feb58",
                "type": "author",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Dillon",
                "github": "dlallan",
                "profileImage": "4.svg",
                "url": "http://127.0.0.1:8000/authors/996feb58"
            },
            "author_displayName": "Dillon",
            "comment": "scary meme 😬",
            "contentType": "text/plain",
            "published": "2022-03-02T18:51:11.709545-07:00",
            "id": "http://127.0.0.1:8000/authors/9c08d862/posts/c69f85a7/comments/5987ee96"
        },
        {
            "type": "comment",
            "author": {
                "id": "http://127.0.0.1:8000/authors/9c08d862",
                "type": "author",
                "host": "http://127.0.0.1:8000/",
                "displayName": "hhaa",
                "github": "dsfadfsfsd",
                "profileImage": "1.svg",
                "url": "http://127.0.0.1:8000/authors/9c08d862"
            },
            "comment": "hello",
            "contentType": "text/plain",
            "published": "2022-03-03T01:30:12.336292-07:00",
            "id": "http://127.0.0.1:8000/authors/9c08d862/posts/c69f85a7/comments/dfaaf03d"
        },
    ]
}
```

#### `404 Not Found`
```JSON
{
  "detail": "Not Found!"
}
```
### POST api/authors/d76fdde8/posts/c69f85a7/comments
##### Example request
```
{
    "comment": "Hello, this is new comment"
}
```

#### `200 Success` 
```
{
    "type": "comment",
    "author": {
        "id": "http://127.0.0.1:8000/authors/9c08d862",
        "type": "author",
        "host": "http://127.0.0.1:8000/",
        "displayName": "hhaa",
        "github": "dsfadfsfsd",
        "profileImage": "1.svg",
        "url": "http://127.0.0.1:8000/authors/9c08d862"
    },
    "author_displayName": "hhaa",
    "comment": "Hello, this is new comment",
    "contentType": "text/plain",
    "published": "2022-03-03T12:00:10.215485-07:00",
    "id": "d0f36196"
}

```

#### `404 Not Found`
```JSON
{
  "detail": "Not Found!"
}
```

## Post Likes
Endpoint: `api/authors/<author_id>/posts/<post_id>/likes`
### GET
#### `200 Success` 
```JSON
{
    "type": "likes",
    "size": 29,
    "likes": [
        {
            "summary": "Bob Liked your post",
            "type": "Like",
            "author": {
                "id": "http://127.0.0.1:8000/authors/2680f90c",
                "type": "author",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Bob",
                "github": "",
                "profileImage": "6.svg",
                "url": null
            },
            "post": "c78c4752",
            "comment": null,
            "object": "http://127.0.0.1:8000/api/authors/2680f90c/posts/c78c4752",
            "@context": "https://www.w3.org/ns/activitystreams"
        }
    ]
}
```
#### `404 Not Found`
```JSON
{
  "detail": "Not found."
}
```

## Comment Likes
Endpoint: `api/authors/<author_id>/posts/<post_id>/comments/<comment_id>/likes`
### GET
#### `200 Success` 
```JSON
{
    "type": "likes",
    "size": 2,
    "likes": [
        {
            "summary": "Alice Liked your comment",
            "type": "Like",
            "author": {
                "id": "http://127.0.0.1:8000/authors/2680f90c",
                "type": "author",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Alice",
                "github": "",
                "profileImage": "6.svg",
                "url": null
            },
            "post": "c78c4752",
            "comment": "e63abd4c",
            "object": "http://127.0.0.1:8000/api/authors/2680f90c/posts/c78c4752",
            "@context": "https://www.w3.org/ns/activitystreams"
        }        
    ]
}
```
#### `404 Not Found`
```JSON
{
  "detail": "Not found."
}
```

## Liked
Endpoint: `api/authors/2680f90c/liked`

### GET
#### `200 SUCCESS`
```JSON
{
    "type": "liked",
    "size": 41,
    "items": [
        {
            "summary": "Dillon Allan really Likes your post",
            "type": "Like",
            "author": {
                "id": "http://127.0.0.1:8000/authors/2680f90c",
                "type": "author",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Dillon",
                "github": "",
                "profileImage": "6.svg",
                "url": null
            },
            "post": "e53631aa",
            "comment": null,
            "object": "http://127.0.0.1:8000/api/authors/2680f90c/posts/e53631aa",
            "@context": "https://www.w3.org/ns/activitystreams"
        }
    ]
}
```
#### `404 Not found`
```JSON
{
    "detail": "Not found."
}
```
## Inbox
Endpoint: `api/authors/<author_id>/inbox` or `api/authors/<author_id>/inbox/page=10&size=5`
### GET (Paginated: default_size = max_size = 1000)
```JSON
{
    "type":"inbox",
    "author":"",
    "items":[]
}
```

### POST
### Like
```JSON
{
    "type": "like", 
    "summary": "Bob Liked your comment",         
    "author": {
        "id": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1278",
        "type": "author",
        "host": "https://squawker-dev.herokuapp.com/",
        "displayName": "Westlife",
        "github": "",
        "profileImage": "https://squawker-dev.herokuapp.com/static/img/6.svg",
        "url": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1278"
    }
    "object": "https://squawker-dev.herokuapp.com/api/authors/3ec26112-ec38-406b-bad0-60585e28f441/posts/185f2128-98ff-45a6-b4b4-c122d535f3ae/comments/f18bce11-3aa8-41cd-851a-9e9d9d14dd55"
}
```
### Follow
```JSON
{
    "type": "follow",
    "actor": {
        "type": "author",
        "id": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1278",
        "host": ""https://squawker-dev.herokuapp.com/",
        "displayName": "user2",
        "url": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1278",
        "github": "",
        "profileImage": "1.svg",
        "birthday": null,
        "email": null,
        "about": null
    },
    "object": {
        "type": "author",
        "id": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1271",
        "host": "https://squawker-dev.herokuapp.com/",
        "displayName": "user1",
        "url": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1271",
        "github": "",
        "profileImage": "3.svg",
        "birthday": null,
        "email": null,
        "about": null
    }
}
```

### Post
```JSON
{
     
            "type": "post", 
            "id": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1278/posts/9fe2945e-4c23-49f4-a618-2cd831885461",  
            "author": {
                "id": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1278",
                "type": "author",
                "host": "https://squawker-dev.herokuapp.com/",
                "displayName": "Westlife",
                "github": "",
                "profileImage": "https://squawker-dev.herokuapp.com/static/img/6.svg",
                "url": "https://squawker-dev.herokuapp.com/authors/a02a6a77-7722-487f-8abf-14edbb5d1278"
            }            
     
}
```

### Comment
```JSON
{
     
        "type":"comment",
        "post": "http://127.0.0.1:8000/authors/0a80d0f8-a5c7-4704-9c91-e10277388e74/posts/7da5c89c-98fc-49f2-815a-13b2cbe40e54",
        "author": {
            "id": "http://127.0.0.1:8000/api/authors/0a80d0f8-a5c7-4704-9c91-e10277388e74",
            "host": "http://127.0.0.1:8000/",
            "displayName": "user1",
            "github": "github.com",
            "profileImage": "3.svg"
        },
        "comment": "HELLO WORLD"
    

}
```
#### `201 Created`
```JSON
{
    "summary": "Bob Liked your comment",
    "type": "Like",
    "author": {
        "id": "http://127.0.0.1:8000/authors/2680f90c",
        "type": "author",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Bob",
        "github": "",
        "profileImage": "6.svg",
        "url": "http://127.0.0.1:8000/api/authors/2680f90c"
    },
    "post": "07c7ce71",
    "comment": null,
    "object": "http://127.0.0.1:8000/api/authors/2680f90c/posts/07c7ce71",
    "@context": "https://www.w3.org/ns/activitystreams"
}
```
#### `200 Success` (already liked by author)
```JSON
{
    "detail": "The author already like this object."
}
```