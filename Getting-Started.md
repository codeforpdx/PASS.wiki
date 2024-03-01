## Installation Instructions

### Prerequisites

PASS currently requires Node version 18.19.0 or higher and npm for our package manager. We recommend using Node Version Manager (NVM) to install Node and npm. To proceed using NVM, perform the following:

1. Download NVM for your system.

* For Mac, Linux, and other POSIX users: https://github.com/nvm-sh/nvm
* For Windows users: https://github.com/coreybutler/nvm-windows

2. Install node version 18:

   ```
   nvm install 18.19.0
   ```

3. Use that node version:

   ```
   nvm use 18.19.0
   ```

4. Check that Node and npm are set up:

   ```
   node -v
   ```
   ```
   npm -v
   ```

   The node version should be 18.19.0 and the npm version should be 10.2.3. If they are not these versions, or if either of those commands cause an error, node has not been installed correctly.

### Clone Repository and Install Dependencies

1. Clone the git repository:

   ```
   git clone https://github.com/codeforpdx/PASS.git
   ```

2. Install project dependencies:

   ```
   npm install
   ```

### Configuration steps

The current version of PASS currently uses .env file to load environment variables. To set up the environment variables:

1. Navigate to the project's root directory

2. Copy the `env.template` file into a `.env` file. With this command:

   ```
   cp env.template .env
   ```

### Launching a Development Podserver

PASS can connect to any solid-spec compliant pod server. However, for testing, it's recommended that you run a server locally. PASS provides tools to make this easy to do.

1. Navigate to the project's root directory

2. Launch the development podserver with:
   
   ```
   npm run podserver
   ``` 

This will launch the pod server. The server will begin listening on [http://localhost:3000](http://localhost:3000) and will create a folder in the PASS project folder called `local_temp_server_files`. You can find all server and pod files there.

![PASS Solid Server Opening Pod Set-up Screen](https://github.com/codeforpdx/PASS/blob/576-README.md-and-Wiki-Getting-Started-Update/wiki-assets/images/community-solid-server-welcom-screen-small.png)

3. Open a browser and navigate to [http://localhost:3000](http://localhost:3000). You should encounter a screen asking you to set up the server and create an account. Create your first account, and your server will be ready for development.

Note: The `npm run podserver` command will launch a server that stores documents on your local file system. If you don't want to store documents and want all server data to be deleted on shutdown, you can run `npm run podserver:temp`


### Launching PASS

1. Navigate to the project's root directory

2. Launch PASS with the command:

   ```
   npm run dev
   ```

3. PASS should launch at [http://localhost:5173](http://localhost:5173). You can now visit that URL and sign into a pod hosted at the OIDC provider of your choice.

![PASS Web Site Main Landing Page image](https://github.com/codeforpdx/PASS/blob/576-README.md-and-Wiki-Getting-Started-Update/wiki-assets/images/pass-landing-page-screen.png)

4. Click the `Login` button on the home page. You should be redirected to your local pod server if everything has been set up correctly.

<!-- ### Quick start guide -->

**[⬆️ Back to Top](#getting-started)**