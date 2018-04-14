# Sign In
**route** : ```/auth/twitter``` or  ```/auth/google```

**Expected response**: 

passport redirects to root (```/```) after twitter/google callback response 


# Authentication check

**route** : ```/api/profile```

**Expected response (JSON)**: 
### if authenticated
```
 {
   authenticated: true,
   userip: ip address,
   username: Twitter Username or Google ID,
   displayname: Twitter or Google Display Name,
   authService: Twitter or Google
 }
```
### if not authenticated
```
 {
   authenticated: false,
   userip: ip address,
   username: null,
   displayname: null,
   authService: null
 }
```

# Guest user

**route** : ```/api/guest```

**Expected response (JSON)**:
```
 {
   authenticated: false,
   userip: ip address,
   username: "Guest",
   displayname: "Guest",
   authService: null
 }
```

# Logging Out

**route** : ```/auth/logout```

**Expected response**: 

passport redirects to root (```/```) after logging out