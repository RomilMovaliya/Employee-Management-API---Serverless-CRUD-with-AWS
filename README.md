# Employee Management CRUD API

A serverless CRUD API for managing employees built with AWS Lambda, DynamoDB, and API Gateway using the Serverless Framework.

## Features

- **Create Employee** - POST /employees
- **Get Employee** - GET /employees/{id}
- **List Employees** - GET /employees
- **Update Employee** - PUT /employees/{id}
- **Delete Employee** - DELETE /employees/{id}

## Employee Data Model

Each employee has the following fields:
- `id` (string, auto-generated UUID)
- `name` (string, required)
- `salary` (number, required)
- `phone` (string, required)
- `email` (string, required)
- `createdAt` (ISO timestamp, auto-generated)
- `updatedAt` (ISO timestamp, auto-updated)

## Prerequisites

1. **Node.js** (v18 or later)
2. **AWS CLI** configured with your credentials
3. **Serverless Framework** installed globally

## Setup

1. Install dependencies:
```bash
npm install
```

2. Install Serverless Framework globally (if not already installed):
```bash
npm install -g serverless
```

3. Configure AWS credentials:
```bash
aws configure
```

## Deployment

Deploy to AWS:
```bash
npm run deploy
```

Remove from AWS:
```bash
npm run remove
```

## API Endpoints

After deployment, you'll get API Gateway endpoints. Example usage:

### Create Employee
```bash
curl -X POST https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/employees \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "salary": 75000,
    "phone": "+1-555-0123",
    "email": "john.doe@company.com"
  }'
```

### Get Employee
```bash
curl https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/employees/{id}
```

### List All Employees
```bash
curl https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/employees
```

### Update Employee
```bash
curl -X PUT https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/employees/{id} \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Smith",
    "salary": 80000,
    "phone": "+1-555-0124",
    "email": "john.smith@company.com"
  }'
```

### Delete Employee
```bash
curl -X DELETE https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/employees/{id}
```

## Configuration

- **Region**: Change in `serverless.yml` (default: us-east-1)
- **Table Name**: employees_table
- **Stage**: Change in `serverless.yml` (default: dev)

## Local Development

Run locally with serverless-offline:
```bash
npx serverless offline
```

## Project Structure

```
├── handlers/
│   ├── create.js    # Create employee handler
│   ├── get.js       # Get single employee handler
│   ├── list.js      # List all employees handler
│   ├── update.js    # Update employee handler
│   └── delete.js    # Delete employee handler
├── serverless.yml   # Serverless configuration
├── package.json     # Dependencies
└── README.md        # This file
```