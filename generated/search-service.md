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
module "search-service" {
  source = "git::https://github.com/timschill/azure-terraform-modules.git?ref=search-service/v2.0.0"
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
| [azurerm_search_service.az_ss](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/search_service) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_az_ss_location"></a> [az\_ss\_location](#input\_az\_ss\_location) | The Azure Region where the Resource Group should exist | `string` | n/a | yes |
| <a name="input_az_ss_name"></a> [az\_ss\_name](#input\_az\_ss\_name) | The Name which should be used for this Search Service | `string` | n/a | yes |
| <a name="input_az_ss_rg"></a> [az\_ss\_rg](#input\_az\_ss\_rg) | The name of the Resource Group where the Search Service should exist | `string` | n/a | yes |
| <a name="input_az_ss_sku"></a> [az\_ss\_sku](#input\_az\_ss\_sku) | The SKU which should be used for this Search Service | `string` | `"free"` | no |
| <a name="input_az_tags"></a> [az\_tags](#input\_az\_tags) | A mapping of tags which should be assigned to all resources | `map(any)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_az_ss_id"></a> [az\_ss\_id](#output\_az\_ss\_id) | Cognitive Search service ID |
| <a name="output_az_ss_primary_key"></a> [az\_ss\_primary\_key](#output\_az\_ss\_primary\_key) | Primary key |
| <a name="output_az_ss_secondary_key"></a> [az\_ss\_secondary\_key](#output\_az\_ss\_secondary\_key) | Secondary key |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v2.0.0 (2024-01-11)
* PR [#13](https://github.com/timschill/azure-terraform-modules/pull/13) - feat: Added cognitive-account module
```
Added first version of the cognitive-account module
```

## v1.1.0 (2024-01-11)
* PR [#12](https://github.com/timschill/azure-terraform-modules/pull/12) - Merge search-service into main
```
Renamed variable.tf to variables.tf
```

## v1.0.0 (2024-01-11)
* PR [#11](https://github.com/timschill/azure-terraform-modules/pull/11) - feat: Added search-service module
```
Added first version of the search-service module
```