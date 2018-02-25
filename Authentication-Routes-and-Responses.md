# Sign In
**route** : ```/auth/twitter```

**Expected response**: 

passport redirects to root (```/```) after twitter callback response 


# Authentication check

**route** : ```/profile```

**Expected response (JSON)**: 
### if authenticated
```
 {
   authenticated: true,
   userip: ip address,
   username: Twitter Username,
   displayname: Twitter Display Name
 }
```
### if not authenticated
```
 {
   authenticated: false,
   userip: ip address,
   username: null,
   displayname: null
 }
```

# Guest user

**route** : ```/guest```

**Expected response (JSON)**:
```
 {
   authenticated: false,
   userip: ip address,
   username: "Guest",
   displayname: "Guest"
 }
```

# Logging Out

**route** : ```/logout```

**Expected response**: 

passport redirects to root (```/```) after logging out