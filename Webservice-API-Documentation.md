# Introduction
Squawker provides a number of RESTful APIs for different objects across the website.

## Authors
TODO

## Author
TODO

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
            "id": "2a07b1eb",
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
            "id": "3899cd65",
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
            "id": "2a07b1eb",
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
                "id": "2a07b1eb",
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
                "id": "3899cd65",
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
                "id": "0e15422b",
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
                "id": "2a07b1eb",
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
        "id": "2a07b1eb",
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
        "id": "0e15422b",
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
    "id": "87ba4ea1",
    "source": "",
    "origin": "",
    "description": "No description",
    "content_type": "text/plain",
    "content": "hello",
    "author": "60a3c33d",
    "categories": [],
    "published": "2022-02-27T13:48:52.379749-07:00",
    "visibility": "friends",
    "unlisted": true,
    "author_image": "0.svg",
    "image": "/media/87ba4ea1/ori_3448610_d9jaygj3yrc3c6dxbb6mnud3doftcnvx90jevwky_set-of-happy-cartoon-kids-faces.jpg"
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



## My Posts
Endpoint: `api/authors/{AUTHOR_ID}/posts/`
### GET /api/authors/60a3c33d/posts/
#### `200 Success`
##### Example response
```
{
    "current user": "test2",
    "author": "test2 user",
    "posts": [
        {
            "type": "post",
            "author_username": "test2",
            "author_displayName": "test2",
            "title": "test post",
            "id": "556000d6",
            "source": "",
            "origin": "",
            "description": "No description",
            "content_type": "text/plain",
            "content": "test content",
            "author": "60a3c33d",
            "categories": [],
            "published": "2022-02-27T15:02:13.364663-07:00",
            "visibility": "public",
            "unlisted": false,
            "author_image": "0.svg",
            "image": null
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

## Posts
Endpoint: `api/posts/`
### GET /api/posts/
#### `200 Success`
##### Example response
```
[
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
    },
    {
        "type": "post",
        "author_username": "test3",
        "author_displayName": "test3",
        "title": "test3 post",
        "id": "f1747a2f",
        "source": "",
        "origin": "",
        "description": "No description",
        "content_type": "text/plain",
        "content": "fggsfhsshsghhf",
        "author": "e4e20f9c",
        "categories": [],
        "published": "2022-02-27T15:46:56.006193-07:00",
        "visibility": "public",
        "unlisted": false,
        "author_image": "3.svg",
        "image": null
    }
}
```



## Image Post
Endpoint: `api/authors/<author_id>/posts/<post_id>/image`
### GET
#### `200 Success` 
The response contains the image attached to the given post.
#### `404 Not Found`
```JSON
{
  "detail": "Post Image Does Not Exist"
}
```

## Comments
TODO

## Likes
TODO

## Liked
TODO

## Inbox
TODO
