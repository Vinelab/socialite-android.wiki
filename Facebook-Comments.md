
This document is dedicated to have an overview on how the Facebook comments integration was developed using the Facebook SDK.

### Graph API

The [Graph API](https://developers.facebook.com/docs/graph-api/overview) as described by Facebook is `the primary way to get data in and out of Facebook's platform`. This API is then by default used to interact with comments on Facebook.

##### Basics

A _Graph_ request is composed of 3 elements:

1. **node**: a defined object, having a unique ID, such as a photo or a comment.
2. **edge**: a connection between 2 nodes, such as the set of comments on a photo.
3. **fields**: a set of parameters to be fetched about an object requested. 

##### Request Structure

After defining the key elements, a _Graph_ request has the following structures:

1. [HTTP-method] graph/[node-id]?[field-name=field-value]
2. [HTTP-method] graph/[node-id]/[edge-name]?[field-name=field-value]

##### Session

In order to make requests using the SDK, a valid AccessToken must be sent along with the _Graph_ request, defining the active user (logged in).

Each request will have a defined HTTP method (GET, POST, etc.).

### Object Comments

In this section we will talk about interacting with Facebook comments using the _Graph_ API. The edge in this case will be the comments node.

##### Listing

In order to fetch the set of comments posted on a Facebook object, a GET request is used as following: `GET graph/[object-id]/comments?fields` where `fields` can be used to specify the needed info of the comments.

Let's say we want the fetch the second page of comments on a photo (a page size is set to 14), with a `reverse_chronological` order and a predefined set of comment's info, the request will look something like this:

`GET graph/[photo-id]/comments?limit=14&after=[after]&summary=true&order=reverse_chronological&fields=id,from,created_time,message,comment_count,can_comment,can_like,like_count,parent,user_likes`

Setting `summary` is used to have more info about the list, like the `total_count`.

The response will include a `paging` object that contains the cursors (where `after` is the id of the next page) needed for pagination.

Note that the `fields` parameter used above can be confused with the overall parameters set named `fields`.

##### Adding

You can add a comment on an object by making a POST request on the object ID, and setting the comment's text using the `message` field:

`POST graph/[object-id/comments?message=[comment-message]`

If the request was successful, the API will only return the `id` of the comment created.

In the case of replying to a comment, the [object-id] will be set to the parent [comment-id].

##### Like/Unlike

The flow of _Graph_ requests is more familiar now. Adding a like on an object (that can be a comment by nature) is making a POST request on the object using the `likes` edge:

`POST graph/[object-id]/likes`

Removing a user's like on an object is triggering a DELETE request using the same edge:

`DELETE graph/[object-id]/likes`

Both requests will return a `success` flag as a result.

### Comments Plugin

The [comments social plugin](https://developers.facebook.com/docs/plugins/comments/) is designed to be used on the Front-End side (web). It doesn't have any support to be used on mobile platforms.

The easiest way to integrate this plugin on mobiles is to load the web plugin in a WebView. This solution will break the UX flow in an application for many reasons, which won't be discussed in this wiki. So what did we do? 

1. Make a _graph_ call to fetch the node object needed.
2. Use the node ID fetched in the described behavior above.

##### External Link Object

To address an external link as a node, first we need to get it's Facebook identifier. This is done by simply making the following request:

`GET graph/id=[link]

No node or edge are set, only an `id` parameter is used. The response will be an open graph object (`og_object`) holding some info along with the identifier of the link on the API.

#### Drawbacks

This plugin does not allow adding comments through _Graph_ requests. It will say it's not designed this way! The only interaction the user can make is posting/deleting a like.