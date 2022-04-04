# The LBDserver client API
This repository contains the code for the [npm module](https://www.npmjs.com/package/lbdserver-client-api) for high-level interactions with LBDserver projects. Module specific documentation can be found [here](https://lbd-hackers.github.io/lbdserver-client-api/). This Wiki shows some examples for using the provided classes and methods in your own projects. 

## General 
### Installation
Install the lbdserver-client-api module with the following command: `npm i lbdserver-client-api`

### Usage and Testing
In order to run tests (`npm run test`) which is also the preferred way of further developing the library (write test and make sure that it passes) you need to first have a local solid community server running, and you need to get credentials that you copy-paste to the `credentials.js` file.

#### Run local Solid Community server
* `npm install -g @solid/community-server`
* `community-solid-server`
* [Register a new account](http://localhost:3000/idp/register/)
* Now you have a new WebId (e.g. http://localhost:3000/test/profile/card#me): a username for the Web!

#### Session: NodeJS
This is needed for running the tests or using the library server-side.
* `npx @inrupt/generate-oidc-token`
* Choose `My Solid Identity provider is not on the list` and type `http://localhost:3000/`
* Choose `No` ("Has your app been pre-registered by the administrator of the Pod server you are signing in to?)
* Type name of the app (`consolid`)
* Open link in browser (eg. http://localhost:3000/idp/auth?client_id=NFJUCr4Yc0ohwMetVisSB&scope=openid%20offline_access%20webid&response_type=code&redirect_uri=http%3A%2F%2Flocalhost%3A3001%2F&code_challenge=nOIZMSXw0u0OL9GJg7hJMVN09gn05xsM_nxlhfkH6rU&state=7eTv9ZA1rPwx2CH1CrTJqIAVafbc95lZOyxpaZ3_1BM&code_challenge_method=S256&prompt=consent) and login
* You should now receive credentials like below

```json
{
  "refreshToken" : "BB",
  "clientId"     : "AA",
  "clientSecret" : "XX",
  "oidcIssuer"   : "http://localhost:3000/",
}
```

Store these at a safe location and import into your code, for example using environment variables. For testing purposes, you can directly use this JSON object in your code or import from a dedicated file.

* You can now authenticate with the following script: 

```
import credentials from './credentials';
import { Session } from "@inrupt/solid-client-authn-node";

async function authenticate(creds) {
    const mySession = new Session();
    await session.login(creds);
    console.log(session.info.webId);
}

authenticate(credentials)
```

#### Session: Browser environment
Use the library @inrupt/solid-client-authn-browser (`npm i @inrupt/solid-client-authn-browser`) and follow the instructions [here](https://docs.inrupt.com/developer-tools/javascript/client-libraries/authentication/). Make sure to include the WebPack polyfills listed [here](https://www.npmjs.com/package/@inrupt/solid-client-authn-browser). If you created a React app using `create-react-app` then you need to run `npm run eject` to make the Webpack configuration files visible in your code repository. An example Webpack config is given in [The LBDserver front-end template](https://github.com/LBD-Hackers/lbdserver-api-demo-react/blob/main/config/webpack.common.js). The front-end authentication logic can also be found in that repository, more specifically [here](https://github.com/LBD-Hackers/lbdserver-api-demo-react/tree/main/src/components/login).

# Functionality
## LbdService


## LbdProject


## LbdDataset


## LbdDistribution


## LbdConcept


