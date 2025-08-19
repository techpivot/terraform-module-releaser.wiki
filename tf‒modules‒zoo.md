# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "tf_modules_zoo" {
  source = "git::ssh://git@github.com/techpivot/terraform-module-releaser.git?ref=tf-modules-zoo-1.0.0"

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

| Name | Source | Version |
|------|--------|---------|
| <a name="module_animal-1"></a> [animal-1](#module\_animal-1) | ../animal | n/a |
| <a name="module_test"></a> [test](#module\_test) | github.com/cloudposse/terraform-null-label.git | 0123456789abcdef0123456789abcdef01234567 |

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `1.0.0` (2025-08-19)

- :twisted_rightwards_arrows:**[PR #227](https://github.com/techpivot/terraform-module-releaser/pull/227)** - 183 semver pattern without v prefix