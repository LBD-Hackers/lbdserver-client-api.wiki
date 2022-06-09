This repository contains the code for the [npm module](https://www.npmjs.com/package/lbdserver-client-api) for high-level interactions with LBDserver projects. Module specific documentation can be found [here](https://lbd-hackers.github.io/lbdserver-client-api/), which is the main information source for the LBDserver client API.

# General 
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

authenticate(credentials);
```

#### Session: Browser environment
Use the library @inrupt/solid-client-authn-browser (`npm i @inrupt/solid-client-authn-browser`) and follow the instructions [here](https://docs.inrupt.com/developer-tools/javascript/client-libraries/authentication/). Make sure to include the WebPack polyfills listed [here](https://www.npmjs.com/package/@inrupt/solid-client-authn-browser). If you created a React app using `create-react-app` then you need to run `npm run eject` to make the Webpack configuration files visible in your code repository. An example Webpack config is given in [The LBDserver front-end template](https://github.com/LBD-Hackers/lbdserver-api-demo-react/blob/main/config/webpack.common.js). The front-end authentication logic can also be found in that repository, more specifically [here](https://github.com/LBD-Hackers/lbdserver-api-demo-react/tree/main/src/components/login).



# Functionality
The [documentation](https://lbd-hackers.github.io/lbdserver-client-api/index.html) provides information on the following classes and their methods: 

* [LbdService](https://lbd-hackers.github.io/lbdserver-client-api/classes/LbdService.LbdService-1.html)
* [LbdProject](https://lbd-hackers.github.io/lbdserver-client-api/classes/LbdProject.LbdProject-1.html)
* [LbdDataset](https://lbd-hackers.github.io/lbdserver-client-api/classes/LbdDataset.LbdDataset-1.html)
* [LbdDistribution](https://lbd-hackers.github.io/lbdserver-client-api/classes/LbdDistribution.LbdDistribution-1.html)
* [LbdConcept](https://lbd-hackers.github.io/lbdserver-client-api/classes/LbdConcept.LbdConcept-1.html)

Example code can be found in the 'tests' folder of this repository, more specifically [here](https://github.com/LBD-Hackers/lbdserver-client-api/blob/main/tests/simulation.spec.ts). To test if everything works according to plan, simply run `npm run test`. This simulation makes use of some [demo data](https://github.com/LBD-Hackers/lbdserver-client-api/tree/main/tests/artifacts), which is organised in [this configuration file](https://github.com/LBD-Hackers/lbdserver-client-api/blob/main/configuration.ts). The simulation is not a real test of the API, however. If you need to simulate a federated AEC project, you can replace the configuration.

```
import {v4} from 'uuid';

export default configuration = {
  projectId: v4(),
  stakeholders: [
    {
      webId: "http://localhost:5000/office1/profile/card#me",
      credentials: {
        "refreshToken" : "PXSVEL00GVCpVwspP4W9LruBsaegWQ8vdQ6bYwr-fRH",
        "clientId"     : "qU-yMZYUCWBAdJ1KKiSmj",
        "clientSecret" : "qk_xuRSDow2KSYbPy9-52p54FUwFCNIwcRMlGu21kDuJ3LGZwEM01ROEe2t81TcNCb5iZ14iMqptBDekz3L1SQ",
        "oidcIssuer"   : "http://localhost:5000/",
      },
      data: [
        {
          path: "./tests/artifacts/duplex.gltf",
          metadata: {
            [RDFS.label]: "geometry",
            [RDFS.comment]: "This is the geometry of the duplex project",
          },
          contentType: "model/gltf+json",
          align: {
            "0ac53fb9-babd-4a7c-a2fa-c8cd698d70ff": {
              identifiers: ["2O2Fr$t4X7Zf8NOew3FLKI"],
            },
          },
        }
      ],
    }
  ],
};
```

This configuration contains a list of the participating stakeholders and the datasets their Pods/project repository needs to contain. Alignment of concepts happens via UUID here. The concepts to align are in the test example restricted to one. Real project alignments, of course, will most likely consist of thousands of identifiers to match. To define matching algorithms is outside the scope of the LBDserver. One basic method, i.e., to align glTF and Turtle (RDF) resources originating from the same IFC file, is described [here](https://pure.tue.nl/ws/files/163377646/5FMA_paper_34_final.pdf). The example resources used in this Wiki and in the simulation script (duplex) are suitable to do this kind of resource alignment. 

# Basic functionality
Some NodeJS scripts can be found [here](https://github.com/LBD-Hackers/lbdserver-client-api/tree/experimental/scripts).

## Create a project 
```
import {LbdProject, LbdService} from 'lbdserver-client-api'

async function createProject(session, projectName) {
            const myService = new LbdService(session)

            // find where your LBDserver projects are allocated (if non-existing: create one)
            let aggregator = await myService.getProjectRegistry(session.info.webId)
            if (!aggregator) aggregator = await myService.createProjectRegistry()

            const accessPoint = aggregator + projectName
            const myProject = new LbdProject(session, accessPoint)
            await myProject.create([], {[RDFS.label]: projectName}, true)
            return myProject
}
```




