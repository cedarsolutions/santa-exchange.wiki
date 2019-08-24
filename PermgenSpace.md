## Permgen Space

I have found in that in Dev Mode, the Java runtime never has enough permgen space by default.  Displaying the login page works fine, but the back-end crashes after login.  To fix this, I increase the permgen space to 128 MB.

Go to **Run > Run Configurations**, find your web application and open it.  On the **Arguments** tab, add `-XX:MaxPermSize=128m` to the **VM Arguments**, then click Apply.

The `gradle eclipse` command actually does this for me now, based on configuration in `build.properties`.  The value in `build.properties` should normally be ok for most people.
