### Setup server locally

#### Cannot clone through `HTTP/HTTPS`

As default, Gogs server listens port 3000, so if you want to clone project through `HTTP/HTTPS` locally, you should execute command like the following:

```
git clone http://localhost:3000/gogits/gogs.git
```

Do not forget the port number!

### Use Gmail as mailer

#### Error 534: `Please log in via your web browser and then try again`

This is because Google does not trust your server, so first you need to visit https://accounts.google.com and log in, then go to https://accounts.google.com/DisplayUnlockCaptcha click `continue`. Now copy the link looks like this(prompt in Gogs server log): https://accounts.google.com/ContinueSignIn?sarp=1&scc=1&plt=AKgnsbvPPN_E_25__nyS*******f18O9uuLNtz0Imw and log in again. Things should work now. Last but not the least, check you `spam` box in case your mail service provider thinks your gmail is a spammer.