### Users

| URI | HTTP Verb | Functionality |
|-----------------|-----------|---------------------------------------------------------------------------|
| /users/register | POST | Creates a new user. |
| /users/login | POST | User logs into the system, which returns a JWT if the login is successful. |
| /users | POST | Create a new user. |
| /users/{id} | PUT | Updates an existing user. |
| /users | GET | Get all users. |
| /users/{id} | GET | Get a single user for a given ID*. |
| /users/{id} | DELETE | Deletes an existing user for a given ID*. |
| /users/{id}/actions | GET | Gets all actions associated with a user ID*. |
| /users/{id}/brands | GET | Gets all brands associated with a user ID*. |
| /users/{id}/applications | GET | Gets all applications associated with a user ID*. |

### Actions

| URI | HTTP Verb | Functionality |
|-----------------|-----------|---------------------------------------------------------------------------|
| /actions | POST | Create a new action. |
| /actions/{id} | PUT | Updates an existing action. |
| /actions | GET | Get all actions. |
| /actions/{id} | GET | Get a single action for a given ID*. |
| /actions/{id}/users | GET | Get all users associated with a given ID*. |
| /actions/{id}/applications | GET | Get all applications associated with a given ID*. |
| /actions/{id}/brands | GET | Get all brands associated with a given ID*. | 
| /actions/users/{id} | GET | Gets all actions associated with a user ID*. |
| /actions/applications/{id} | GET | Gets all actions associated with an application ID*. |
| /actions/brands/{id} | GET | Get all actions associated with a brand ID*. |
| /actions/{id} | DELETE | Deletes an existing task for a given ID*. |

### Brands

| URI | HTTP Verb | Functionality |
|-----------------|-----------|---------------------------------------------------------------------------|
| /brands | POST | Creates a new brand. |
| /brands/{id} | PUT | Updates an existing brand entry for a given ID*. |
| /brands | GET | Gets all brands. |
| /brands/{id} | GET | Get a single brand for a given ID*. |
| /brands/{id}/users | GET | Gets all users for a given brand ID*. |
| /brands/{id}/applications | GET | Gets all applications for a given brand ID*. |
| /brands/{id}/actions | GET | Gets all actions for a given brand ID*. |
| /brands/users/{id} | GET | Gets all brands associated with a user ID*. |
| /brands/applications/{id} | GET | Gets all brands associated with an application ID*. |
| /brands/actions/{id} | GET | Gets all brands associated with an action ID*. |
| /brands/{id}/actions | DELETE | Gets all actions for a given brand ID*. |

### Applications

| URI | HTTP Verb | Functionality |
|-----------------|-----------|---------------------------------------------------------------------------|
| /applications | POST | Creates a new application. |
| /applications/{id} | PUT | Updates an existing application. |
| /applications | GET | Gets all applications. |
| /applications/{id} | GET | Get a single application for a given ID*. |
| /applications/{id}/users | GET | Gets all users for a given application ID*. |
| /applications/{id}/actions | GET | Gets all actions for a given application ID*. |
| /applications/{id}/brands | GET | Gets all brands for a given application ID*. |
| /applications/users/{id} | GET | Gets all applications associated with a given user ID*. |
| /applications/actions/{id} | GET | Gets all applications associated with a given action ID*. |
| /applications/brands/{id} | GET | Gets all applications associated with a given brand ID*. |
| /application/{id} | DELETE | Deletes an existing application for a given ID*. |


\* The value of the ID comes from the route parameter.