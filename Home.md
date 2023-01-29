# Welcome to the pallas documentation

This documentation provides all the information needed to interact with the Pallas API. It includes detailed information about the available routes, request and response formats, and any authentication or authorization requirements.

The documentation is organized by resource, with each resource having its own page that lists all available routes for that resource. There are also sections for general information about the API, such as authentication and error handling.

Please use the navigation menu on the left to explore the documentation. If you have any questions or feedback, please open an issue on the GitHub repository.

## How to run the project locally

This project is designed for ease of execution and contribution, and you can run it locally with the following steps.

1. Clone the repository:

```bash
git clone https://github.com/miguel5g/pallas.git
cd pallas
```

2. Install dependencies:

```bash
npm install
```

3. Set up environment variables:

```bash
cp .env.example .env.development
```

_**Note:** Fill in the required values in the `.env.development` file._

4. Start the development containers:

```bash
npm run docker:dev:up
```

5. Launch the project:

```bash
npm run start:dev
```
