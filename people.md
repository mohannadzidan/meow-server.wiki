Table of Contents
- [Overview](#overview)
- [Get user by id or username](#get-user-by-id-or-username)
  - [Query parameters (one of them must be present)](#query-parameters-one-of-them-must-be-present)
  - [Error Codes](#error-codes)
- [Get user posts](#get-user-posts)
  - [Path variables](#path-variables)
  - [Query parameters](#query-parameters)
  - [Response Body Payload](#response-body-payload)
  - [Error Codes](#error-codes-1)
- [Get user followers](#get-user-followers)
  - [Response Body Payload](#response-body-payload-1)
- [Get user followings](#get-user-followings)
  - [Response Body Payload](#response-body-payload-2)
  - [Error Codes](#error-codes-2)
- [Follow someone](#follow-someone)
  - [Error Codes](#error-codes-3)

### Overview

<br>

### Get user by id or username

You can get user data by issuing an HTTP GET request to the User `users:lookup` endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/people/users:lookup
```

#### Query parameters (one of them must be present)
| Parameter | description              |
| --------- | ------------------------ |
| id        | the id of the user       |
| username  | the username of the user |

A successful request is indicated by a `200 OK` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN | Indicates that the id is invalid.                 |
| USER_NOT_FOUND   | _self-explanatory_                                |


<br>

### Get user posts

You can get posts posted by a user (10 most recent posts) by issuing an HTTP GET request to the following endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/people/:userId/posts
```

#### Path variables
| Variable | Required | Description        |
| -------- | -------- | ------------------ |
| userId   | Yes      | The id of the user |

#### Query parameters
| Parameter | Required | Default   | description                                                     |
| --------- | -------- | --------- | --------------------------------------------------------------- |
| before    | Optional | MAX_VALUE | limits the results to only posts created before this timestamp. |
| after     | Optional | 0         | limits the results to only posts created after this timestamp.  |

#### Response Body Payload
[`Post[]`](entities#Post-entity) 

A successful request is indicated by a `200 OK` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| EXPIRED_ID_TOKEN | Indicates that the id token needs to be refreshed |
| INVALID_ID_TOKEN | Indicates that the id is invalid.                 |
| USER_NOT_FOUND   | _self_explanatory_                                |


### Get user followers
You can get the followers of a user by issuing an HTTP GET request to the following endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/people/:USER_ID/followers
```

#### Response Body Payload
[`User[]`](Entities#User-entity) 

| Features                                                                                   |
| ------------------------------------------------------------------------------------------ |
| [Querying with specific fields](endpoints-features#querying-with-specific-fields) feature. |


A successful request is indicated by a `200 OK` HTTP status code.

<br>

### Get user followings
You can get the followings of a user by issuing an HTTP GET request to the following endpoint

**Authentication** Required

**Method** GET

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/people/:USER_ID/followings
```

#### Response Body Payload
[`User[]`](Entities#User-entity) 

| Features                                                                                   |
| ------------------------------------------------------------------------------------------ |
| [Querying with specific fields](endpoints-features#querying-with-specific-fields) feature. |

A successful request is indicated by a `200 OK` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| ID_TOKEN_EXPIRED | Indicates that the id token needs to be refreshed |
| ID_TOKEN_INVALID | Indicates that the id is invalid.                 |
| USER_NOT_FOUND   | _self-explanatory_                                |

<br>

### Follow someone
You can set the follow state of user by issuing an HTTP POST request to the following endpoint

**Authentication** Required

**Method** POST

**Content-Type** application/json

**Endpoint**
```
http/[HOST]/api/people/:sourceUser/followings/:targetUser
```

A successful request is indicated by a `204 OK` HTTP status code.

#### Error Codes
| Code             | Description                                       |
| ---------------- | ------------------------------------------------- |
| ID_TOKEN_EXPIRED | Indicates that the id token needs to be refreshed |
| ID_TOKEN_INVALID | Indicates that the id is invalid.                 |
| USER_NOT_FOUND   | _self-explanatory_                                |

