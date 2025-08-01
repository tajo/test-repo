# Test Repository for GitHub Workflow Dispatcher

This repository contains test workflows for the GitHub Workflow Dispatcher app.

## Available Workflows

### 1. Test Workflow (`test.yml`)
A simple workflow with customizable inputs:
- `message`: Custom message to display
- `environment`: Target environment (development/staging/production)

### 2. Testserver Simulation (`testserver-simulation.yml`)
Simulates the testserver workflow from vercel/front:
- `TESTSERVER_IMAGE_SHA`: Image SHA to test
- `TESTSERVER_IMAGE_PUBLISH`: Whether to publish as latest

## Setup Instructions

1. **Create the repository on GitHub:**
   ```bash
   cd ~/Projects/test-repo
   git init
   git add .
   git commit -m "Initial commit with test workflows"
   ```

2. **Create repository on GitHub:**
   - Go to https://github.com/new
   - Name it `test-repo`
   - Create as private repository
   - Don't initialize with README

3. **Push to GitHub:**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/test-repo.git
   git branch -M main
   git push -u origin main
   ```

4. **Install your GitHub App:**
   - Go to your GitHub App settings
   - Click "Install App"
   - Select your `test-repo`

## Testing the Dispatcher

1. **Update your `.env.local` in the dispatcher app:**
   ```
   GITHUB_OWNER=YOUR_USERNAME
   GITHUB_REPO=test-repo
   ```

2. **Test the simple workflow:**
   ```bash
   curl -X POST http://localhost:3000/api/dispatch \
     -H "Authorization: Bearer your-api-key" \
     -H "Content-Type: application/json" \
     -d '{
       "workflow_id": "test.yml",
       "ref": "main",
       "inputs": {
         "message": "Hello from dispatcher!",
         "environment": "development"
       }
     }'
   ```

3. **Test the testserver simulation:**
   ```bash
   curl -X POST http://localhost:3000/api/dispatch \
     -H "Authorization: Bearer your-api-key" \
     -H "Content-Type: application/json" \
     -d '{
       "workflow_id": "testserver-simulation.yml",
       "ref": "main",
       "inputs": {
         "TESTSERVER_IMAGE_SHA": "abc123",
         "TESTSERVER_IMAGE_PUBLISH": "false"
       }
     }'
   ```

4. **Check the results:**
   - Go to https://github.com/YOUR_USERNAME/test-repo/actions
   - You should see your workflows running

## Workflow Files

- `.github/workflows/test.yml` - Simple test workflow
- `.github/workflows/testserver-simulation.yml` - Testserver simulation workflow