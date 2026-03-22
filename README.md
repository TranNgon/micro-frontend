# Micro Frontend Setup Demo

This repository demonstrates a full Angular webpack module federation micro frontend setup. It contains a shell host app and two remotes for products and orders.

## Folder Structure
- shell
- products
- orders

### Shell App
The shell host application loads the remote micro frontends.

### Remotes
- **Products**: Micro frontend for product features.
- **Orders**: Micro frontend for order features.

## Setup Instructions
1. Clone the repository.
2. Navigate to the shell directory and install dependencies:
   ```bash
   cd shell
   npm install
   ```
3. Navigate to products and orders directories and install dependencies:
   ```bash
   cd ../products
   npm install
   cd ../orders
   npm install
   ```
4. To start the applications, use the following commands in separate terminal windows:
   - For Shell:
     ```bash
     npm run start:shell
     ```
   - For Products:
     ```bash
     npm run start:products
     ```
   - For Orders:
     ```bash
     npm run start:orders
     ```
   - To start all applications concurrently, run:
     ```bash
     npm run start:all
     ```

## Testing Instructions
- Ensure all applications are running simultaneously.
- Access the shell app at `http://localhost:4200`.
- Navigate through the routing to see lazy-loaded remote apps.

## Scripts
Add the following scripts in your `package.json` for concurrent running:
```json
"scripts": {
  "start:shell": "ng serve shell",
  "start:products": "ng serve products",
  "start:orders": "ng serve orders",
  "start:all": "concurrently 'npm run start:shell' 'npm run start:products' 'npm run start:orders'"
}
```
