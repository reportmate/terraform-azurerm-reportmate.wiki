# terraform-azurerm-reportmate

This repo is the Terraform module that deploys a complete ReportMate stack on
Azure: a PostgreSQL Flexible Server, two Container Apps (the Next.js dashboard
and the FastAPI backend), Web PubSub for the live event stream, Key Vault,
Application Insights, an Entra ID app registration for sign-in, and an optional
Front Door in front of a custom domain.

It does not contain the application code. The dashboard and API images are
pulled from a container registry; this module wires them together and hands them
their configuration.

## Where this sits

ReportMate agents on Windows and macOS post telemetry to the API. The API writes
to Postgres and broadcasts change events over Web PubSub. The dashboard reads
through the API and subscribes to the event stream. This module provisions
everything under that description except the agents.

| Repo | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | Windows agent (C# / .NET) |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac) | macOS agent |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | Cross-platform admin CLI |
| [reportmate-mcp](https://github.com/reportmate/reportmate-mcp) | MCP server exposing the fleet to AI agents |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | Marketing site, reportmate.app |

## Contents

| Page | What it covers |
|---|---|
| [[Prerequisites]] | Tooling, Azure permissions, and the things you must create before the first apply |
| [[Getting-Started]] | Backend, tfvars, first apply, database init |
| [[Architecture]] | Module layout, traffic flow, how the two containers talk |
| [[Inputs]] | Every root input variable, with type, default and meaning |
| [[Outputs]] | Every root output |
| [[Resources]] | Every Azure and Entra object the module creates |
| [[State-and-Backends]] | Backend wiring, what is in state, `prevent_destroy` |
| [[Upgrading]] | Provider constraints, image tags, and changes that force a rebuild |
| [[Cost]] | Which variables actually drive spend, and what to turn down |
| [[Troubleshooting]] | Failure modes visible in the module code, and the fix |

## Quick facts

- Terraform `>= 1.5`, `azurerm ~> 4.33`, `azuread ~> 2.0`.
- The backend is declared as `backend "azurerm" {}` with no inline settings, so
  it must be supplied at `terraform init`.
- The resource group is read with a `data` source. Terraform does not create it
  and will not delete it.
- The PostgreSQL server and database carry `prevent_destroy`.
- MIT licensed.
