# Outputs

The root module exposes six outputs. All of them concern the optional Function
App or the maintenance job — there are no root outputs for the dashboard URL,
the API URL, the database FQDN or the Key Vault URI, even though the submodules
produce them.

## Root outputs

| Name | Type | Description |
|---|---|---|
| `function_app_name` | `string` or `null` | Name of the Function App. `null` unless `enable_functions` is true |
| `function_app_url` | `string` or `null` | Default hostname of the Function App. `null` unless `enable_functions` is true. This is the hostname, not a URL with a scheme |
| `function_app_identity_principal_id` | `string` or `null` | Principal ID of the Function App's system-assigned identity. `null` unless `enable_functions` is true |
| `maintenance_job_name` | `string` | Name of the database maintenance Container App Job |
| `maintenance_schedule` | `string` | Cron schedule of the maintenance job |
| `maintenance_job_id` | `string` | Resource ID of the maintenance Container App Job |

None are marked sensitive.

## Reaching the things that are not output

Until the root module grows outputs for them, get these from the CLI or by
adding your own `output` block referencing the submodule.

| What you want | Submodule output | CLI alternative |
|---|---|---|
| Dashboard URL | `module.containers.frontend_url` | `az containerapp show --name <frontend app> --resource-group rg-reportmate-prod --query properties.configuration.ingress.fqdn -o tsv` |
| API URL | `module.containers.api_url` | same, with the API app name |
| PostgreSQL FQDN | `module.database.postgres_fqdn` | `az postgres flexible-server show --name <server> --resource-group rg-reportmate-prod --query fullyQualifiedDomainName -o tsv` |
| Key Vault URI | `module.key_vault[0].key_vault_uri` | `az keyvault show --name kv-reportmate-prod --query properties.vaultUri -o tsv` |
| Entra client ID | `module.auth.application_id` | `az ad app list --display-name ReportMate --query "[].appId" -o tsv` |
| Front Door endpoint | `module.networking[0].front_door_endpoint` | `az afd endpoint show` |

## Submodule outputs

Useful when you are consuming a submodule directly or adding a root output.

### `database`

| Name | Sensitive | Description |
|---|---|---|
| `postgres_fqdn` | | FQDN of the PostgreSQL server |
| `postgres_name` | | Server name |
| `database_name` | | Database name |
| `connection_string` | yes | Full `postgresql://` URL including the password |

### `storage`

| Name | Sensitive | Description |
|---|---|---|
| `storage_account_id` | | Resource ID |
| `storage_account_name` | | Account name |
| `storage_account_access_key` | yes | Primary access key |
| `storage_connection_string` | yes | Primary connection string |
| `queue_name` | | Name of the ingestion queue (`osquery-ingest`) |

### `messaging`

| Name | Sensitive | Description |
|---|---|---|
| `web_pubsub_id` | | Resource ID |
| `web_pubsub_hostname` | | Service hostname |
| `web_pubsub_connection_string` | yes | Primary connection string |

### `monitoring`

| Name | Sensitive | Description |
|---|---|---|
| `app_insights_id` | | Application Insights resource ID |
| `app_insights_name` | | Instance name |
| `app_insights_key` | yes | Instrumentation key |
| `app_insights_connection_string` | yes | Connection string |
| `log_analytics_id` | | Workspace resource ID |
| `log_analytics_workspace_id` | | Workspace GUID |
| `log_analytics_workspace_name` | | Workspace name |
| `log_analytics_workspace_key` | yes | Primary shared key |

### `identity`

| Name | Description |
|---|---|
| `managed_identity_id` | Resource ID |
| `managed_identity_client_id` | Client ID, used for Azure SDK auth in the containers |
| `managed_identity_principal_id` | Principal ID, used for role assignments |
| `managed_identity_name` | Name |

### `containers`

| Name | Sensitive | Description |
|---|---|---|
| `container_app_environment_id` | | Container Apps environment resource ID |
| `container_registry_login_server` | | ACR login server, `null` unless `use_custom_registry` |
| `frontend_fqdn` | | Dashboard FQDN, `null` if no dashboard is deployed |
| `frontend_url` | | Dashboard URL, or the string `No frontend deployed` |
| `frontend_prod_url` | | Dashboard URL built from the latest revision FQDN |
| `frontend_dev_url` | | Always `null`; no dev container app is defined |
| `api_fqdn` | | API FQDN |
| `api_url` | | API URL |
| `api_container_app_id` | | API container app resource ID |
| `acr_login_server` | | ACR login server, or `existing_registry_server` |
| `acr_admin_username` | yes | ACR admin username, empty unless `use_custom_registry` |
| `acr_admin_password` | yes | ACR admin password, empty unless `use_custom_registry` |

### `key_vault`

| Name | Sensitive | Description |
|---|---|---|
| `key_vault_id` | | Vault resource ID |
| `key_vault_name` | | Vault name |
| `key_vault_uri` | | Vault URI |
| `secret_names` | | Map of logical name to the secret name in the vault |
| `db_password_secret_id` | yes | Secret ID |
| `postgres_server_name_secret_id` | | Secret ID |
| `db_username_secret_id` | | Secret ID |
| `db_name_secret_id` | | Secret ID |
| `azure_ad_client_id_secret_id` | yes | Secret ID |
| `azure_ad_tenant_id_secret_id` | yes | Secret ID |
| `client_passphrase_secret_id` | yes | Secret ID |
| `devops_group_object_id_secret_id` | yes | Secret ID |
| `custom_domain_name_secret_id` | | Secret ID |
| `nextauth_secret_id` | yes | Secret ID |

### `auth`

| Name | Sensitive | Description |
|---|---|---|
| `application_id` | | Client ID of the dashboard app registration |
| `application_object_id` | | Object ID of the application |
| `service_principal_id` | | Object ID of the service principal |
| `service_principal_application_id` | | Application ID of the service principal |
| `tenant_id` | | Tenant ID |
| `client_secret_id` | | Key ID of the generated client secret |
| `client_secret_value` | yes | The client secret |
| `nextauth_secret` | yes | Generated NextAuth secret |
| `environment_variables` | yes | Map of the eight env vars the dashboard needs |
| `container_app_env_vars` | | The same values shaped as a list for `az containerapp update` |
| `key_vault_secret_names` | | Names of the auth secrets in Key Vault, or `null` when no vault is configured |
| `app_roles` | | Map of role value to id, display name and description |
| `application_homepage_url`, `application_logout_url`, `redirect_uris` | | Echo of the configured URLs |
| `oauth_configuration` | | Authorization, token, userinfo, issuer and JWKS endpoints for the tenant |
| `oidc_api_client_id` | | Client ID of the API app registration, `null` when `enable_oidc_api` is false |
| `oidc_issuer` | | v2.0 issuer URL for the tenant |
| `oidc_api_audience` | | Comma-separated accepted audiences, empty when OIDC is disabled |
| `setup_instructions` | | Human-readable post-apply checklist |

### `functions`

| Name | Sensitive | Description |
|---|---|---|
| `function_app_id` | | Resource ID |
| `function_app_name` | | Name |
| `function_app_default_hostname` | | Default hostname |
| `function_app_identity_principal_id` | | System-assigned identity principal ID |
| `function_app_identity_tenant_id` | | Identity tenant ID |
| `storage_account_name` | | Name of the Function App's own storage account |
| `storage_account_primary_key` | yes | Its primary access key |

### `maintenance`

| Name | Description |
|---|---|
| `job_id` | Container App Job resource ID |
| `job_name` | Job name |
| `schedule` | Cron schedule |

### `networking`

| Name | Description |
|---|---|
| `front_door_endpoint` | Front Door endpoint URL |
| `front_door_profile_name` | Profile name |
| `custom_domain_validation_token` | TXT record value for domain validation |
| `ssl_certificate_setup` | Object with the domain, endpoint hostname, validation token and the DNS steps to take |
