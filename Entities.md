Table of Contents
- [User entity](#user-entity)
- [Post entity](#post-entity)
- [Comment entity](#comment-entity)
- [AuthResponse entity](#authresponse-entity)
   

### User entity
| Property Name         | Type   | Description                                                 |
| --------------------- | ------ | ----------------------------------------------------------- |
| id                    | number | The uid of the current user                                 |
| email                 | string | The email of the account.                                   |
| username              | string | The username for the account.                               |
| displayName           | string | The display name for the account.                           |
| displayImageUrl       | string | The photo Url for the account.                              |
| birthdate             | number | the timestamp in seconds of the user birth date             |
| location              | number | The specified living location of the user                   |
| bio                   | number | The bio of the user                                         |
| registrationTimestamp | number | The timestamp, in seconds, that the account was created at. |
| followersCount        | number | Number of users that follow this account                    |
| followingsCount       | number | Number of users that this account follows                   |

<br>

### Post entity
| Property Name | Type   | Description                                        |
| ------------- | ------ | -------------------------------------------------- |
| id            | number | The uid of the post                                |
| sharedPostId  | number | The uid of the original post that this post shared |
| userId        | number | The id of the user that posted this post           |
| content       | string | The content of the post                            |
| timestamp     | number | The timestamp in seconds                           |
| likesCount    | number | the number of likes on this post                   |
| commentsCount | number | the number of comments on this post                |
| sharesCount   | number | the number of shares for this post                 |

<br>

### Comment entity
| Property Name | Type   | Description                |
| ------------- | ------ | -------------------------- |
| id            | number | The id of the comment      |
| postId        | number | The id of the post         |
| userId        | number | The id of the user         |
| content       | string | The content of the comment |
| timestamp     | number | The timestamp in seconds   |

<br>

### AuthResponse entity
| Property Name | Type   | Description                                          |
| ------------- | ------ | ---------------------------------------------------- |
| idToken       | string | Auth ID token for the authenticated user.            |
| refreshToken  | string | Auth refresh token for the authenticated user.       |
| localId       | number | The uid of the authenticated user.                   |
| expiresIn     | number | The number of seconds in which the ID token expires. |
| email         | string | The email for the authenticated user.                |

<br>
