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
module "storage-container" {
  source = "git::https://github.com/timschill/azure-terraform-modules.git?ref=storage-container/v1.0.0"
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
| [azurerm_storage_container.az_sa_container](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_container) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_az_sa_container_name"></a> [az\_sa\_container\_name](#input\_az\_sa\_container\_name) | The Name of the Storage Account container | `string` | n/a | yes |
| <a name="input_az_sa_name"></a> [az\_sa\_name](#input\_az\_sa\_name) | The Name of the Storage Account | `string` | n/a | yes |
| <a name="input_az_sa_container_type"></a> [az\_sa\_container\_type](#input\_az\_sa\_container\_type) | The Access Level configured for this Container. | `string` | `"private"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_az_sa_container_id"></a> [az\_sa\_container\_id](#output\_az\_sa\_container\_id) | Storage container ID |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.0 (2024-01-11)
* PR [#10](https://github.com/timschill/azure-terraform-modules/pull/10) - feat: Added storage-container module
```
Added first version of the storage-container module
```

