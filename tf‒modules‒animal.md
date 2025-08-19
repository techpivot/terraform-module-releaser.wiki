# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "tf_modules_animal" {
  source = "git::ssh://git@github.com/techpivot/terraform-module-releaser.git?ref=tf-modules-animal-1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_name"></a> [name](#input\_name) | n/a | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_name2"></a> [name2](#output\_name2) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `1.0.0` (2025-08-19)

- :twisted_rightwards_arrows:**[PR #227](https://github.com/techpivot/terraform-module-releaser/pull/227)** - 183 semver pattern without v prefix