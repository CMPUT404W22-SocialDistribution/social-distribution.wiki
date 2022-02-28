# Introduction
Squawker provides a number of RESTful APIs for different objects across the website.

## Authors
TODO

## Author
TODO

## Friends
TODO

## Friend Request
TODO

## Post
TODO

## Image Post
Endpoint: `api/authors/<author_id>/posts/<post_id>/image`
### GET
#### `200 Success` 
The response contains the image attached to the given post.
#### `404 Not Found`
```JSON
{
  'detail': 'Post Image Does Not Exist'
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
