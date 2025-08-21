# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "tf_modules_kms" {
  source = "git::git::ssh://git@github.com/techpivot/terraform-module-releaser.git?ref=tf-modules-kms-1.0.0"

  # See inputs below for additional required parameters
  latest_tag_version_number = 1.0.0
  latest_tag = tf-modules-kms-1.0.0
  module_name = tf-modules-kms
  module_source = git::ssh://git@github.com/techpivot/terraform-module-releaser.git
  module_name_terraform = tf_modules_kms
}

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

## `1.0.0` (2025-08-21)

- :twisted_rightwards_arrows:**[PR #227](https://github.com/techpivot/terraform-module-releaser/pull/227)** - major: Add support for `tag-directory-separator` and `use-version-prefix` inputs, with workflow, config, and mock/test improvements