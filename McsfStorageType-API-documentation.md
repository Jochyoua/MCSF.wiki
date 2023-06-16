## McsfStorageType Interface

The `McsfStorageType` interface represents the interface for all MCSF storage types.

### Methods

```java
DatabaseConnector getDatabaseConnector()
```

- Returns the database connector.

---

```java
void deleteUser(User user)
```

- Deletes a user from the User database.

Parameters:
- `user`: The user to be deleted.

---

```java
String getName()
```

- Gets the name of this Storage type.

Returns:
- The string name.

---

```java
void addOrUpdateUser(UUID uuid, String name, boolean status)
```

- Adds or updates a user in the database.

Parameters:
- `uuid`: The UUID of the user.
- `name`: The name of the user.
- `status`: The status of the user.

---

```java
boolean getUserStatus(UUID uuid)
```

- Gets the status of a user.

Parameters:
- `uuid`: The UUID of the user.

Returns:
- The status of the user.

---

```java
Set<User> getUserList()
```

- Gets the list of users.

Returns:
- The user list.

---

```java
@Nullable User getUser(Object object)
```

- Gets a User from an Object.

Parameters:
- `object`: The object representing the user.

Returns:
- The User object. Returns null if the user does not exist.

---

```java
void importData(Set<String> stringData, Set<User> userData, Set<String> whitelistData, Set<String> globalData, Set<String> regexList)
```

- Imports data from another database type.

Parameters:
- `stringData`: The set of blacklisted swears.
- `userData`: The set of users.
- `whitelistData`: The set of whitelist swears.
- `globalData`: The set of global swears.
- `regexList`: The set of custom regex patterns.

---

```java
Set<String> getGlobalList()
```

- Gets the list of global swears.

Returns:
- The global swear list.

---

```java
void addGlobal(String word)
```

- Adds a global swear to the global database.

Parameters:
- `word`: The word to add.

---

```java
void removeGlobal(String word)
```

- Removes a global swear from the global database.

Parameters:
- `word`: The word to remove.

---

```java
Set<String> getSwearList()
```

- Gets the list of blacklisted swears.

Returns:
- The swear list.

---

```java
void addSwear(String word)
```

- Adds a swear to the blacklist database.

Parameters:
- `word`: The word to add.

---

```java
void removeSwear(String word)
```

- Removes a swear from the blacklist database.

Parameters:
- `word`: The word to remove.

---

```java
Set<String> getWhitelistList()
```

- Gets the list of whitelisted words.

Returns:
- The whitelist.

---

```java
void addWhitelist(String word)
```

- Adds a word to the whitelist database.

Parameters:
- `word`: The word to add.

---

```java
void removeWhitelist(String word)
```

- Removes a word from the whitelist database.

Parameters:
- `word`: The word to remove.

---

```java
Set<String> getRegexList()
```

- Gets the list of custom regex patterns.

Returns:
- The regex pattern list.

---

```java
void addRegex(Pattern pattern)
```

- Adds a custom regex pattern to the regex database.

Parameters:
- `pattern`: The regex pattern to add.

---

```java
void remove

Regex(Pattern pattern)
```

- Removes a custom regex pattern from the regex database.

Parameters:
- `pattern`: The regex pattern to remove.

---

```java
void reloadData()
```

- Reloads the database information.

This concludes the API documentation for the `McsfStorageType` interface.