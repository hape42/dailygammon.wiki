User and password are entered in the Login dialog. 

The two values are stored in **[NSUserDefaults](https://developer.apple.com/documentation/foundation/nsuserdefaults/)**.

For each website access it must be ensured that a cookie is set.

The values from the **NSUserDefaults** make this possible without having to branch to the login dialog each time.
