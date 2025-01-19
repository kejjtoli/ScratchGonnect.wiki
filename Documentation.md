# Installation

**Run this command in your terminal in order to use this package**
```
go get github.com/kejjtoli/ScratchGonnect@latest
```
You should also run this command in order to get all dependencies
```
go mod tidy
```

# Sessions

**Creating a new session (lets you use features that require logging in)**
```go
// Log into a scratch session
session := scratchgonnect.NewSession("username", "pass")
```
*If you log in succesfully this function should return a session struct that you can use later on for functions that require authentication. All functions that need a session struct in their parameters require creating a new session.*

# Users

**Getting a user struct**
```go
// Returns a user struct
user := scratchgonnect.GetUser("kajtolmation")
```
*Getting a user struct is required to run functions regarding the user. If you want to reduce the amount of API calls you can make a new user object with just their id and username and most functions will work with that user.*
