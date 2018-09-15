### Welcome to the dvvy-web wiki!

dvvy is built with Express, Mongoose, React, and Redux.

Here is how the app is structured

`/server` - This is the top level directory, it contains all the express and mongoose related items.

Inside of this directory is:

1. `/client` - Which contains all frontend React elements
2. `/config` - All of the production and development keys for APIs
3. `/middlewares` - Custom express middleware for auth checking and repetitive tasks
4. `/models` - All of the mongoose model files for database relations
5. `/routes` - The express routes for the clients use to get data (POST, GET, etc.)
6. `/services` - Any type of outside services that require more config eg. passport for authentication with Google OAuth 2.0

`/client` - Contains the frontend React elements. This includes all of the Redux logic as well.

The main elements are located inside of the `/client/src` directory. These include:

1. `/actions` - Action creators for redux state management
2. `/components` - React components that contain the frontend logic
3. `/reducers` - Reducers for redux state management
4. `/styles` - CSS styles
5. `/utils` - Any extra functionality that needs to be compartmentalized

