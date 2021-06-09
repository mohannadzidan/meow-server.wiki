
Table of Contents
- [Overview](#overview)
- [Create post](#create-post)
  - [Request Body Payload (<?> indicates optional)](#request-body-payload--indicates-optional)
  - [Error Codes](#error-codes)
- [Delete post](#delete-post)
  - [Error Codes](#error-codes-1)
- [Get post by id](#get-post-by-id)
  - [Path variables](#path-variables)
  - [Response Body Payload](#response-body-payload)
  - [Error Codes](#error-codes-2)
- [Get newsfeed posts](#get-newsfeed-posts)
  - [Query parameters](#query-parameters)
  - [Error Codes](#error-codes-3)
- [Create comment](#create-comment)
  - [Request Body Payload](#request-body-payload)
  - [Response Body Payload](#response-body-payload-1)
  - [Error Codes](#error-codes-4)
- [Delete comment](#delete-comment)
  - [Error Codes](#error-codes-5)
- [Get comment by id](#get-comment-by-id)
  - [Path variables](#path-variables-1)
  - [Response Body Payload](#response-body-payload-2)
  - [Error Codes](#error-codes-6)
- [Get comments on a post](#get-comments-on-a-post)
  - [Path variables](#path-variables-2)
  - [Query parameters](#query-parameters-1)
  - [Response Body Payload](#response-body-payload-3)
  - [Error Codes](#error-codes-7)
- [Like a post](#like-a-post)
  - [Path variables](#path-variables-3)
  - [Response Body Payload](#response-body-payload-4)
  - [Error Codes](#error-codes-8)

### Overview
The following API endpoints can be used to perform CRUD operations on posts and comments

### Create post

You can create a post by issuing an HTTP POST request to the following endpoint

**Authentication** Required

**Method** POST

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/posts:create
```

#### Request Body Payload (<?> indicates optional)
| Property Name    | Type   | Description                     |
| ---------------- | ------ | ------------------------------- |
| content          | string | The content of the post         |
| sharedPostId <?> | string | Id of another post to be shared |

A successful request is indicated by a `201 CREATED` HTTP status code.

#### Error Codes
| Code                  | Description                                       |
| --------------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN      | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN      | Indicates that the id is invalid.                 |
| SHARED_POST_NOT_FOUND | _self-explanatory_                                |

### Delete post

You can delete a post by issuing an HTTP DELETE request to the following endpoint

**Authentication** Required

**Method** DELETE

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/posts/:postId
```

A successful request is indicated by a `204 NO CONTENT` HTTP status code.

#### Error Codes
| Code              | Description                                            |
| ----------------- | ------------------------------------------------------ |
| EXPIRED_ID_TOKEN  | Indicates that the id token needs to be refreshed      |
| INVALID_ID_TOKEN  | Indicates that the id is invalid.                      |
| PERMISSION_DENIED | If the post doesn't belong to the  authenticating user |
| POST_NOT_FOUND    | _self-explanatory_                                     |

### Get post by id

You can get any post by id by issuing an HTTP GET request to the following endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/posts/:id
```

#### Path variables
| Variable | Required | Description |
| -------- | -------- | ----------- |
| id       | Yes      | The post id |

#### Response Body Payload
[`Post`](entities#Post-entity)

A successful request is indicated by a `200 OK` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN | Indicates that the id is invalid.                 |
| POST_NOT_FOUND   | _self-explanatory_                                |



### Get newsfeed posts

You can get posts from people who the user follows by issuing an HTTP GET request to the following endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/posts
```

#### Query parameters
| Parameter | Required | Default   | description                                                     |
| --------- | -------- | --------- | --------------------------------------------------------------- |
| before    | Optional | MAX_VALUE | limits the results to only posts created before this timestamp. |
| after     | Optional | 0         | limits the results to only posts created after this timestamp.  |

A successful request is indicated by a `200 OK` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN | Indicates that the id is invalid.                 |

### Create comment

You can create a comment by issuing an HTTP POST request to the following endpoint

**Authentication** Required

**Method** POST

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/:postId/comments:create
```

#### Request Body Payload
| Property Name | Type   | Description                |
| ------------- | ------ | -------------------------- |
| content       | string | The content of the comment |

#### Response Body Payload
[`Comment`](entities#Comment-entity)

A successful request is indicated by a `201 CREATED` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN | Indicates that the id is invalid.                 |
| POST_NOT_FOUND   | _self-explanatory_                                |

### Delete comment

You can delete a comment by issuing an HTTP DELETE request to the following endpoint

**Authentication** Required

**Method** DELETE

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/posts/:postId/comments/:commentId
```

A successful request is indicated by a `204 NO CONTENT` HTTP status code.

#### Error Codes
| Code              | Description                                               |
| ----------------- | --------------------------------------------------------- |
| EXPIRED_ID_TOKEN  | Indicates that the id token needs to be refreshed         |
| INVALID_ID_TOKEN  | Indicates that the id is invalid.                         |
| PERMISSION_DENIED | if the comment doesn't belong to the authenticating user. |
| POST_NOT_FOUND    | _self-explanatory_                                        |
| COMMENT_NOT_FOUND | _self-explanatory_                                        |

<br>

### Get comment by id

You can get a comment by id by issuing an HTTP GET request to the following endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/:postId/comments/:commentId
```

#### Path variables
| Variable  | Required | Description           |
| --------- | -------- | --------------------- |
| postId    | Yes      | the id of the post    |
| commentId | Yes      | The id of the comment |

#### Response Body Payload
[`Comment`](entities#Comment-entity)


A successful request is indicated by a `200 OK` HTTP status code.

#### Error Codes
| Code              | Description                                       |
| ----------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN  | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN  | Indicates that the id is invalid.                 |
| COMMENT_NOT_FOUND | _self-explanatory_                                |
| POST_NOT_FOUND    | _self-explanatory_                                |

<br>

### Get comments on a post

You can get comments of a post by issuing an HTTP GET request to the following endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/posts/:postId/comments
```

#### Path variables
| Variable | Required | Description         |
| -------- | -------- | ------------------- |
| :postId  | Yes      | The id of the post. |

#### Query parameters
| Parameter | Required | Default   | description                                                        |
| --------- | -------- | --------- | ------------------------------------------------------------------ |
| before    | Optional | MAX_VALUE | limits the results to only comments created before this timestamp. |
| after     | Optional | 0         | limits the results to only comments created after this timestamp.  |

#### Response Body Payload
[`Comment[]`](entities#Comment-entity)

A successful request is indicated by a `200 OK` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN | Indicates that the id is invalid.                 |
| POST_NOT_FOUND   | _self-explanatory_                                |

<br>


<br>

### Like a post
You can toggle like state of a post by issuing an HTTP POST request to the Newsfeed `posts:like` endpoint

**Authentication**
Required

**Method**
POST

**Content-Type**
application/json

**Endpoint**
```
http/[HOST]/api/newsfeed/posts:like/:postId
```
 
#### Path variables
| Variable | Required | Description        |
| -------- | -------- | ------------------ |
| postId   | Yes      | The id of the post |

#### Response Body Payload
| Property Name | Type    | Description                                   |
| ------------- | ------- | --------------------------------------------- |
| liked         | boolean | Is this post liked by the authenticating user |
| likeCount     | number  | The new likes count                           |

A successful request is indicated by a `201 OK` HTTP status code.


#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| ID_TOKEN_EXPIRED | Indicates that the id token needs to be refreshed |
| ID_TOKEN_INVALID | Indicates that the id is invalid.                 |
| POST_NOT_FOUND   | _self-explanatory_                                |
