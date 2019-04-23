# Appendix A
## Snippet 1
```java
/**
* Creates a user in the data layer.
* @param user an instance of the User class with mandatory fields id, userName, email, and password
* @throws UserMissingLocationException if user object is missing valid location object (only unique location id is required)
* @throws UserIdDuplicationException if user has id already existing in the data layer
* @throws UserNameDuplicationException if user has userName already existing in the data layer
* @throws UserEmailDuplicationException if user has email already existing in the data layer
* @throws CreateUserException if some other unexpected error occurred
*/
void createUser(User user) throws UserIdDuplicationException,
       UserNameDuplicationException, UserEmailDuplicationException,
       CreateUserException, UserMissingLocationException ;
```
## Snippet 2
```sql
INSERT INTO user (id, user_name, email, password) VALUES ( ? , ? , ? , ? )
INSERT INTO location (id, street_name, street_number, city, country, spatial_point) VALUES ( ? , ? , ? , ? , ? , ST_GeomFromText( ? , ? ))
INSERT INTO location_user ( location_id, user_id ) VALUES ( ? , ? )
```