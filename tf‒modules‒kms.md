# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "tf_modules_kms" {
  source = "git::ssh://git@github.com/techpivot/terraform-module-releaser.git?ref=tf-modules-kms-v2.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 0.12 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | ~> 3.0 |

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #378](https://github.com/techpivot/terraform-module-releaser/pull/378)** - feat: implement semantic versioning modes and conventional commits support
- feat!: Testing breaking change kms

## `v1.0.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #378](https://github.com/techpivot/terraform-module-releaser/pull/378)** - feat: implement semantic versioning modes and conventional commits support