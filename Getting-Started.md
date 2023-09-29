# Getting Started

##Installation Instructions

### Prerequisites

PASS currently requires Node version 16 or higher and npm for our package manager. We recommend using Node Version Manager (NVM) to install Node and npm. To proceed using NVM, perform the following:

1. Download NVM for your system.

* For Mac, Linux, and other POSIX users: https://github.com/nvm-sh/nvm
* For Windows users: https://github.com/coreybutler/nvm-windows

2. Install node version 16:

   ```
   nvm install 16
   ```

3. Use that node version:

   ```
   nvm use 16
   ```

4. Check that Node and npm are set up:

   ```
   node -v
   ```
   ```
   npm -v
   ```

   If either of those commands error, Node has not been installed correctly.

### Clone Remote Repository and Install Dependencies

1. Clone the git repository:

   ```
   git clone https://github.com/codeforpdx/PASS.git
   ```

2. Install project dependencies:

   ```
   npm install
   ```

3. Run the project:

   ```
   npm run dev
   ```

4. PASS should launch at [http://localhost:5173](http://localhost:5173). You can now visit that URL and sign into a pod hosted at the OIDC provider of your choice.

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

   This will launch the pod server. The server will begin listening on `http://localhost:3000` and will create a folder in the PASS project folder called `local_temp_server_files`. You can find all server and pod files there.

3. Open a browser and navigate to `http://localhost:3000`. You should encounter a screen asking you to set up the server and create an account. Create your first account, and your server will be ready for development.

4. Launch PASS with `npm run dev`. Click the `Login` button on the home page. If everything has been set up right, you should be redirected to your local pod server to finish login.

Note: The `npm run podserver` command will launch a server that stores documents on your local file system. If you don't want to store documents and want all server data to be deleted on shutdown, you can run `npm run podserver:temp`


### Launching PASS

1. Navigate to the project's root directory

2. Launch PASS with the command:

   ```
   npm run dev
   ```

3. PASS should launch at `http://localhost:5173`. You can now visit that URL and sign into a pod hosted at the OIDC provider of your choice.

### Troubleshooting Installation

### Quick start guide