# My Stellar App

![screenshot](./public/img1.png)
![screenshot](./public/img2.png)
![screenshot](./public/img3.png)


contract address - "CBM65EOECO45LCR7DHZOYJVKC4T2MRWZO35WKUJM2YXJM6WQ2LGRSZJT"

A React-based frontend application for interacting with the Stellar blockchain, featuring a smart contract for a simple "Hello World" functionality.

## Features

- **React Frontend**: Built with Vite for fast development and hot module replacement (HMR).
- **Stellar Integration**: Uses the Stellar SDK to interact with the Stellar network.
- **Smart Contract**: Includes a Rust-based Stellar smart contract for "Hello World" operations.
- **ESLint Configuration**: Configured with ESLint for code quality.

## Prerequisites

Before running this project, ensure you have the following installed:

- **Node.js**: Version 20.19+ or 22.12+ (we recommend the latest LTS).
- **Rust**: For building the Stellar smart contract (install via [rustup](https://rustup.rs/)).
- **Stellar CLI**: For deploying and interacting with contracts (install via [Stellar CLI](https://developers.stellar.org/docs/tools/developer-tools/cli/)).

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd my-stellar-app
   ```

2. **Install frontend dependencies**:
   ```bash
   npm install
   ```

3. **Build the smart contract** (optional, if you want to deploy or test locally):
   ```bash
   cd contract
   cargo build --release
   ```

## Usage

### Running the Development Server

Start the Vite development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173/`.

### Building for Production

Build the application for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

### Smart Contract

The smart contract is located in the `contract/` directory. It's a simple "Hello World" contract written in Rust.

To deploy the contract to the Stellar testnet:

1. Ensure you have the Stellar CLI installed and configured.
2. Build the contract as described above.
3. Deploy using the Stellar CLI or integrate deployment into your workflow.

For more details on the contract, see the [contract README](contract/README.md).

## Project Structure

```
my-stellar-app/
├── public/                 # Static assets
├── src/                    # React application source
│   ├── assets/             # Images and other assets
│   ├── App.jsx             # Main App component
│   ├── main.jsx            # Application entry point
│   └── index.css           # Global styles
├── lib/                    # Utility libraries (e.g., stellar.js for Stellar SDK)
├── contract/               # Stellar smart contract (Rust)
│   └── contracts/
│       └── hello-world/    # Hello World contract
├── package.json            # Node.js dependencies and scripts
├── vite.config.js          # Vite configuration
└── eslint.config.js        # ESLint configuration
```

## Development

- **Linting**: Run ESLint to check code quality:
  ```bash
  npm run lint
  ```

- **Hot Module Replacement**: Enabled by default with Vite for fast development.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes and ensure tests pass.
4. Submit a pull request.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Resources

- [Stellar Documentation](https://developers.stellar.org/)
- [Vite Documentation](https://vitejs.dev/)
- [React Documentation](https://react.dev/)
