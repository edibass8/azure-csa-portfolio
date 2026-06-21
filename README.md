 Lab 01 - Create Azure Resource Group

## Objective
Create my first Azure resource group using Azure CLI.

## Commands Used

az login

az account show

az group create --name rg-csa-learning-dev --location westeurope

az group list --output table

## Result
The resource group `rg-csa-learning-dev` was created successfully in the `westeurope` region.

## What I Learned
- How to log in to Azure using Azure CLI.
- How to confirm the active Azure subscription.
- How to create a resource group from Terminal.
- How to list Azure resource groups in table format.