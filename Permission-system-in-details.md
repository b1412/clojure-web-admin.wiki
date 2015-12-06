
## Permission System
This project support organization-based authentication.

You should add a column named 'creater_id' to your table, and add 'belongs-to' relationship to 'User'
entity in you entity definition.

```clojure
(defent computer
  (k/belongs-to user {:fk :creator_id}))
```

Then you can query the table depend on current logged-in user.

The following scope  of query  are supported out of the box:


### System

The user can operate all the records in the table.

### orgs (TODO)

The user can operate records  created by users in his organization and all the sub-organizations.

### org

The user can operate records created by users in his organization

### user

The use can  operate records created by himself.

### Query API

The query API is  korma API compatible which can meet your simple requirements.

http://sqlkorma.com/docs#select

```clojure

query-entity([entity params])

;;; usage (query-entity user {:id 1})
;;; usage (query-entity user {})

```clojure

### Create API

### Update API

### Delete API
