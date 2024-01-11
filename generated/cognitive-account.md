<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->
<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.
```hcl
module "cognitive-account" {
  source = "git::https://github.com/timschill/azure-terraform-modules.git?ref=cognitive-account/v1.0.0"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.5.5 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 3.86.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | ~> 3.86.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_cognitive_account.az_ca](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cognitive_account) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_az_ca_custom_subdomain_name"></a> [az\_ca\_custom\_subdomain\_name](#input\_az\_ca\_custom\_subdomain\_name) | The subdomain name used for token-based authentication | `string` | n/a | yes |
| <a name="input_az_ca_kind"></a> [az\_ca\_kind](#input\_az\_ca\_kind) | Specifies the type of Cognitive Service Account that should be created | `string` | n/a | yes |
| <a name="input_az_ca_location"></a> [az\_ca\_location](#input\_az\_ca\_location) | Specifies the supported Azure location where the resource exists | `string` | n/a | yes |
| <a name="input_az_ca_name"></a> [az\_ca\_name](#input\_az\_ca\_name) | Specifies the name of the Cognitive Service Account | `string` | n/a | yes |
| <a name="input_az_ca_resource_group"></a> [az\_ca\_resource\_group](#input\_az\_ca\_resource\_group) | The name of the resource group in which the Cognitive Service Account is created | `string` | n/a | yes |
| <a name="input_az_ca_sku_name"></a> [az\_ca\_sku\_name](#input\_az\_ca\_sku\_name) | Specifies the SKU Name for this Cognitive Service Account | `string` | n/a | yes |
| <a name="input_az_ca_dynamic_throttling_enabled"></a> [az\_ca\_dynamic\_throttling\_enabled](#input\_az\_ca\_dynamic\_throttling\_enabled) | Whether to enable the dynamic throttling for this Cognitive Service Account | `string` | `"false"` | no |
| <a name="input_az_ca_network_acls"></a> [az\_ca\_network\_acls](#input\_az\_ca\_network\_acls) | A mapping of properties | `any` | <pre>{<br>  "default_action": "Allow",<br>  "ip_rules": []<br>}</pre> | no |
| <a name="input_az_tags"></a> [az\_tags](#input\_az\_tags) | A mapping of tags which should be assigned to all resources | `map(any)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_az_ca_endpoint"></a> [az\_ca\_endpoint](#output\_az\_ca\_endpoint) | The endpoint used to connect to the Cognitive Service Account |
| <a name="output_az_ca_id"></a> [az\_ca\_id](#output\_az\_ca\_id) | The ID of the Cognitive Service Account |
| <a name="output_az_ca_identity"></a> [az\_ca\_identity](#output\_az\_ca\_identity) | n/a |
| <a name="output_az_ca_primary_access_key"></a> [az\_ca\_primary\_access\_key](#output\_az\_ca\_primary\_access\_key) | A primary access key which can be used to connect to the Cognitive Service Account |
| <a name="output_az_ca_secondary_access_key"></a> [az\_ca\_secondary\_access\_key](#output\_az\_ca\_secondary\_access\_key) | The secondary access key which can be used to connect to the Cognitive Service Account |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.0 (2024-01-11)
* PR [#13](https://github.com/timschill/azure-terraform-modules/pull/13) - feat: Added cognitive-account module
```
Added first version of the cognitive-account module
```

