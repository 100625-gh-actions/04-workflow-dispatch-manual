# 04 - Workflow Dispatch (Manual Trigger)

## What This Demonstrates

How to create a workflow that can be triggered **manually** from the GitHub Actions tab, with custom inputs like dropdowns, checkboxes, and text fields.

## How It Works

1. Go to the **Actions** tab in your repository
2. Select the **"Manual Deploy"** workflow from the left sidebar
3. Click the **"Run workflow"** button
4. Fill in the inputs:
   - **Environment:** Choose `staging` or `production` from the dropdown
   - **Debug mode:** Check to enable extra logging
   - **Version:** Type a version tag (e.g., `v1.2.3`)
5. Click **"Run workflow"** to start it

## Key Concepts

| Concept | What It Means |
|---------|---------------|
| `workflow_dispatch` | Creates a manual "Run workflow" button |
| `type: choice` | Creates a dropdown menu with predefined options |
| `type: boolean` | Creates a checkbox (true/false) |
| `type: string` | Creates a free-text input field |
| `${{ inputs.xxx }}` | Access the value of an input in your workflow |
| `if: ${{ inputs.debug == true }}` | Conditional step based on input value |

## Input Types Available

| Type | UI Element | Example |
|------|-----------|---------|
| `string` | Text field | Version tag, branch name |
| `boolean` | Checkbox | Debug mode on/off |
| `choice` | Dropdown | Environment selection |

## When to Use Manual Triggers

- **Deployments** that you want to control manually
- **Maintenance tasks** like database migrations
- **On-demand reports** or data processing
- **Testing/debugging** specific configurations
- Any workflow you want to run **on demand** rather than automatically

## File Structure

```
.github/
  workflows/
    manual.yml          <-- Manual trigger workflow with inputs
deploy.sh               <-- Mock deployment script
README.md               <-- This file
```
