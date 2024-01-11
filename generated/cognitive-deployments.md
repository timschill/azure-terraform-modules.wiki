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
module "cognitive-deployments" {
  source = "git::https://github.com/timschill/azure-terraform-modules.git?ref=cognitive-deployments/v1.0.0"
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
| [azurerm_cognitive_deployment.az_ca_deployment](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cognitive_deployment) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_az_ca_deployment_account_id"></a> [az\_ca\_deployment\_account\_id](#input\_az\_ca\_deployment\_account\_id) | Specifies the supported Azure location where the resource exists | `string` | n/a | yes |
| <a name="input_az_ca_deployment_name"></a> [az\_ca\_deployment\_name](#input\_az\_ca\_deployment\_name) | Specifies the name of the Cognitive Service Account | `string` | n/a | yes |
| <a name="input_az_ca_deployment_model"></a> [az\_ca\_deployment\_model](#input\_az\_ca\_deployment\_model) | A mapping of properties | `any` | <pre>{<br>  "format": "OpenAI",<br>  "name": "gpt-35-turbo",<br>  "version": "1106"<br>}</pre> | no |
| <a name="input_az_ca_deployment_rai_policy"></a> [az\_ca\_deployment\_rai\_policy](#input\_az\_ca\_deployment\_rai\_policy) | The name of RAI policy | `string` | `"Microsoft.Default"` | no |
| <a name="input_az_ca_deployment_scale"></a> [az\_ca\_deployment\_scale](#input\_az\_ca\_deployment\_scale) | A mapping of properties | `any` | <pre>{<br>  "capacity": 1,<br>  "type": "Standard"<br>}</pre> | no |
| <a name="input_az_ca_deployment_upgrade_option"></a> [az\_ca\_deployment\_upgrade\_option](#input\_az\_ca\_deployment\_upgrade\_option) | Deployment model version upgrade option | `string` | `"OnceCurrentVersionExpired"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_az_ca_id"></a> [az\_ca\_id](#output\_az\_ca\_id) | The ID of the Deployment for Azure Cognitive Services Account |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.0 (2024-01-11)
* PR [#14](https://github.com/timschill/azure-terraform-modules/pull/14) - feat: Added cognitive-deployments module
```
Added first version of cognitive-deployments module
```

