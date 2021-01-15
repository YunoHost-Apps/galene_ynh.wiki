### groupname.json

```
{
	"op": [{"username": "admin", "password": "1234"}],
	"presenter": [
		{"username": "mom", "password": "0000"},
		{"username": "dad", "password": "1111"}
	],
	"contact": "username@domain.com",
 	"comment": "Public Conference",
 	"description": "a human-readable description of the group; this is displayed on the landing page for public groups.",
 	"autolock": true,
	"public": true,
	"max-clients": 20,
	"max-history-age": 14400,
	"allow-recording": true,
	"allow-anonymous": true,
	"allow-subgroups": true,
	"redirect": "",
	"codecs": ["vp8", "opus"]
}
```

### TURN server test
To check if the TURN server is up and running, type `/relay-test` in the chat box; if the TURN server is properly configured, you should see a message saying that the relay test has been successful.

### How do I record my lecture?

Make sure `allow-recording` is set in your group configuration. Log-in as an operator, then say `/record` before you start your lecture. Don't forget to say `/unrecord` at the end. You will find your recordings under `https://server.example.com/recordings/groupname/`. 



