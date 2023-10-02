<a id="#"> </a>

Background: Applying for social care requires a significant amount of personal documentation. 
For those experiencing housing insecurity it is impractical to maintain these documents and facilitate a means of transferring them to case workers.
The design of PASS aims lower this barrier to aide. 
PASS is built as a decentralized platform using SOLID to offer full user control, data portability, and interoperability.

---

###  High-level architectural overview

Solid is composed of the following key components:

- Pod: A Pod is a personal data store that is owned and controlled by the user. It can be hosted by the user themselves, or by a Pod provider of choice.
- Pod Provider: A Pod Provider is an entity that provides the infrastructure and services needed to host Pods.
- Resource Server: The Resource Server is the component that stores and manages the data in a Pod. It is responsible for providing access to the data to authorized users and applications.
- Identity Provider: The Identity Provider is the component that authenticates users and provides them with access to their Pods.
- Linked Data: Solid Pods use linked data to represent and store data. Linked data is a way of representing data on the web such that it can be easily linked to other data.

Interacting with a solid pod includes the following steps:
- The user authenticates with an Identity Provider and receives a WebID, which is a unique identifier for the user.
- The user selects a Pod Provider and creates a Pod.
- The user's WebID is associated with the Pod, and the user is granted access to the Pod.
- The user can then store and manage data in the Pod.
- Applications can request access to the data in the Pod with the user's consent.
- The Identity Provider authorizes or denies the access request.
- If the access request is authorized, the application is granted access to the data in the Pod.

---

###  Feature Technical Documents

###  Description of key architectural components

###  Diagrams (system architecture, component diagrams)

###  How different components interact

###  Data flow within the system

---

### Product Tech Stack

![tech stack](https://drive.google.com/uc?id=1Vkn9hGlSyv6Y9tY_R6SfEGoj5MJTGDDy)

#### Front End:
- [React.js 18](https://react.dev/)
  - Used for JavaScript front-end library/framework
- [React Paginate](https://www.npmjs.com/package/react-paginate)
  - Used for pagination
- [React Router](https://reactrouter.com/en/main)
  - Used for routing to pages not built within React
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)
  - Used for unit testing
- [Material UI](https://material-ui.com/)
  - Used for CSS framework
  

### Back End:
- [Community Solid Server](https://github.com/CommunitySolidServer)
  - Used for the server
- [SOLID](https://solidproject.org)
  - Used for the decentralized database
  - [Getting started as a Solid Developer](https://solidproject.org/developers/tutorials/getting-started)
- [Inrupt](https://inrupt.com/)
  - Used for APIs to interact with SOLID data 

### Development Libraries:
- [DayJS](https://day.js.org/)
  - Used for JavaScript date library
- [JSDoc](https://devhints.io/jsdoc)
  - Used for documenting codebase
- [Prettier](https://prettier.io/)
  - Used for code formatting
- [ESLint](https://eslint.org/)
  - Used for code analysis
- [Vite](https://vitejs.dev)
  - Used for project scaffolding
- [Vitest](https://vitest.dev/)
  - Used for unit testing
- [JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
  - Used as the primary coding language
- [Node.js](https://nodejs.org/)
  - Used for the server
- [NPM](https://www.npmjs.com)
  - Used for package management
- [crypto-js](https://www.npmjs.com/package/crypto-js)
  - Used for cryptographic algorithms
- [zxing-js/browser](https://github.com/zxing-js/browser)
  - Used for barcode image processing

### Applications/Communication:
- [GitHub](https://github.com/)
  - Used for development and version control
  - [PASS GitHub repository](https://github.com/codeforpdx/PASS/)
- [Google Meet](https://meet.google.com/)
  - Used for meetings
- [Discord](https://discord.com/)
  - Used for text and voice communication
  - [Join our Discord link](https://discord.gg/x6b573et)
- [Figma](https://www.figma.com/)
  - Used for design collaboration
  - [PASS Figma board](https://www.figma.com/file/BfsGjGbFUVvtqNq18sykoY/Pass-Project?type=design&node-id=1216-2986&mode=design)

[Top of page ⬆️](#)

[TOC 📖](#_Sidebar.md)
