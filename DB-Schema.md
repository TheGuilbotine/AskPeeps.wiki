![DB Schema](https://github.com/TheGuilbotine/AskPeeps/blob/main/AskPeeps-DB.png)


***


# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| username        | string     | not null     |
| email           | string     | not null     |
| f_name          | string     | not null     |
| l_name          | string     | not null     |
| birth_date      | integer    | not null     |
| hashed_password | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |

**Indexes**
* __Users__ PK Yes, Unique Yes

**Constraints**
* __email__ Unique Yes
* __username__ Unique Yes

**Associations**
* Questions
* Responses
* Flags
* Votes



# Questions
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | integer    | not null     |
| question        | text       | not null     |
| answered        | boolean    | nullable     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |

**Indexes**
* __Questions__ PK Yes, Unique Yes
* __user_id__ FK Yes > users.id

**Associations**
* Users
* Responses
* Votes
* Flags
* Tags

# Responses
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | integer    | not null     |
| question_id     | integer    | not null     |
| response        | text       | not null     |

**Indexes**
* __Responses__ PK Yes, Unique Yes
* __user_id__ FK Yes > users.id
* __question_id__ FK Yes > questions.id

**Associations**
* Users
* Questions
* Flags
* Votes


# Flags
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| response_id     | integer    | nullable     |
| question_id     | integer    | nullable     |
| flag_type       | string     | not null     |

**Indexes**
* __Flags__ PK Yes, Unique Yes
* __response_id__ FK Yes > responses.id
* __question_id__ FK Yes > questions.id

**Associations**
* Questions
* Responses


# Votes
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | integer    | nut null     |
| response_id     | integer    | nullable     |
| question_id     | integer    | nullable     |
| is_yes_vote     | boolean    | not null     |

**Indexes**
* __Votes__ PK Yes, Unique Yes
* __user_id__ FK Yes > user.id
* __response_id__ FK Yes > responses.id
* __question_id__ FK Yes > questions.id

**Associations**
* Users
* Responses
* Questions


# Tags
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| tag_word        | string     | nut null     |

**Indexes**
* __Tags__ PK Yes, Unique Yes

**Associations**
* Questions

# Question Tag Joins
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| tag_id          | integer    | nut null     |
| question_id     | integer    | not null     |

**Indexes**
* __QuestionTagJoins__ PK Yes, Unique Yes
* __tag_id__ FK Yes > tags.id
* __question_id__ FK Yes > questions.id

**Associations**
* Tags
* Questions