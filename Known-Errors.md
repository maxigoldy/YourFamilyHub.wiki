# path-to-regexp

 This may help if the Node server is getting an error with `path-to-regexp` when starting. This will appear on a default installation of the module via `npm install`.

 > **Warning:** The `path-to-regexp` module is broken. We are going to fix it and continue on startup.

 ## Steps to Fix

 1. Go to:

   ```
   /node_modules/path-to-regexp/src/
   ```
2. Open the following file:

   ```
   index.ts
   ```
3. Remove every line that includes:

   ```
   DEBUG_URL
   ```
4. **Do not reinstall or delete all modules**, otherwise you will need to fix it again.

 > **Success:** All lines including `DEBUG_URL` anywhere should be deleted. You can then start the Node.js server as expected.

 ## Example

 This example is based on `path-to-regexp@8.2.0`.

 The `index.ts` file should be modified according to the version you have installed. Make sure to apply the fix yourself because the exact source code may differ between versions.

 For example, this line:

```
const DEBUG_URL = "https://git.new/pathToRegexpError";
```

 should be removed or commented out:

```
// const DEBUG_URL = "https://git.new/pathToRegexpError";
```

 The same applies to code that references `DEBUG_URL`.

 For example:

```
throw new TypeError(`Unterminated quote at ${pos}: ${DEBUG_URL}`);
```

 should become:

```
// throw new TypeError(`Unterminated quote at ${pos}: ${DEBUG_URL}`);
```

 Another example:

```
throw new TypeError(`Missing parameter name at ${i}: ${DEBUG_URL}`);
```

 should become:

```
// throw new TypeError(`Missing parameter name at ${i}: ${DEBUG_URL}`);
```

 Additional references to `DEBUG_URL` in the file should also be removed or commented out.

 ## Important

 Do **not** delete the entire `node_modules` directory and run `npm install` again after applying this fix.

 If you reinstall the dependencies, the original `path-to-regexp` package will be installed again and the fix will need to be applied again.

 ## After the Fix

 Once all references to `DEBUG_URL` have been removed or commented out, start the Node.js server again.

 The server should then be able to start without the `path-to-regexp` error.

------------------------------------------------
# Node.js is not installed

 If you are getting the error that Node.js is not installed, make sure to install it as this little guide is showing.

 > **INFORMATION:** With this guide you are installing the Node.js runtime and npm.

 ## Windows

 1. [[Download Node.js](https://nodejs.org/en/download/)](<https://nodejs.org/en/download/>) from the official site (**Windows version**).
2. You may need to restart your PC before Node.js is recognized.
3. Try to run the following command in Command Prompt:

```
node -help
```

---

 ## Linux

 ### Debian / Ubuntu

```
sudo apt install nodejs npm
```

 ### CentOS / RHEL-based distributions

```
sudo yum install nodejs npm
```

 ### Fedora

```
sudo dnf install nodejs npm
```

 ### Other Linux distributions

```
wget -qO nodesource_setup.sh https://deb.nodesource.com/setup_22.x
sudo -E bash nodesource_setup.sh
sudo apt-get install -y nodejs npm
```

---

 ## MacOS

 ### Installer

 1. [[Download Node.js](https://nodejs.org/en/download/)](<https://nodejs.org/en/download/>) from the official site (**macOS version**).
2. You may need to restart your Mac before Node.js is recognized.
3. Try to run the following command in Terminal:

```
node -help
```

 ### Homebrew

 Install Homebrew:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

 Then install Node.js:

```
brew install node
```