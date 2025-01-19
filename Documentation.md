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

### Creating a new session
```go
// Log into a scratch session
session := scratchgonnect.NewSession("username", "pass")
```
If you log in succesfully this function should return a session struct that you can use later on for functions that require authentication. All functions that need a session struct in their parameters require creating a new session.

# Users

### Getting a user struct
```go
// Returns a user struct
user := scratchgonnect.GetUser("kajtolmation")
```
Getting a user struct is required to run functions regarding the user. If you want to reduce the amount of API calls you can make a new user object with just their id and username and most functions will work with that user.

### Getting followed/following users
```go
// Returns an array of user followers
followers := user.GetFollowers()

// Returns an array of followed users
following := user.GetFollowing()
```

### Following/unfollowing a user
*Requires authentication*
```go
// Follows user with session
user.Follow(*session)

// Unfollows user with session
user.Unfollow(*session) 
```

### Posting comments under profile
*Requires authentication*
```go
// Posts comment under profile
user.PostComment(*session, "content", "parent_id", "comentee_id")
```
parent_id and comentee_id parameters can be left as "", they're used for replying to other comments.

# Turbowarp Cloud

### Connecting to Turbowarp cloud
```go
// Connects to turbowarp websocket and performs handshake
cloud := scratchgonnect.ConnectTurbowarpCloud("username", "1121839236")
```
If you succesfully connect to the turbowarp cloud variable websocket you will get back a cloudsocket struct, that you can use to modify cloud variables for that project. This function creates and returns a new cloudsocket struct and updates values of all variables in that project.

### Setting/getting cloud variables
```go
// Sets variable t1 to value of 314
cloud.SetVariable("t1", 314)

// Returns value of variable t2 (may be outdated)
v := cloud.GetVariable("t2")
```

### Listening to cloud variable changes
```go
// Listen for cloud messages
func main() {
	cloud.Listen(cloud_listener)
}

// Prints out the name of the variable that changed and it's current value
func cloud_listener(cloud *scratchgonnect.CloudSocket, variable_name string, value int) {
	fmt.Println(variable_name, value)
}
```
Warning: The function cloud.Listen() performs an infinite loop listening to websocket messages.

### Closing cloud connection
```go
// Closes the websocket connection to Turbowarp cloud servers
cloud.DisconnectCloud()   
```









