# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "null_random" {
  source = "git::https://github.com/techpivot/terraform-modules-demo.git?ref=null/random/v1.2.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_random"></a> [random](#provider\_random) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [random_string.random](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_length"></a> [length](#input\_length) | The length of the string | `string` | `16` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_random_string"></a> [random\_string](#output\_random\_string) | Random string value |

<!-- END_TF_DOCS -->

# Changelog

## `v1.2.0` (2024-10-15)

- [PR #5](https://github.com/techpivot/terraform-modules-demo/pull/5) - feat: allow random string length to be configurable

## `v1.1.0` (2024-10-11)

- [PR #4](https://github.com/techpivot/terraform-modules-demo/pull/4) - feat: add another demo module null/random
- feat: add another demo module null/random<br><br>- Introduced a new demo module for testing purposes.<br>- This module will be used for random functionality testing.

## `v1.0.0` (2024-10-10)

- [PR #4](https://github.com/techpivot/terraform-modules-demo/pull/4) - feat: add another demo module null/random
- feat: add another demo module null/random<br><br>- Introduced a new demo module for testing purposes.<br>- This module will be used for random functionality testing.

<h4 align="center"><sub align="middle">Powered by <img src="https://raw.githubusercontent.com/techpivot/terraform-module-releaser/refs/heads/main/assets/github-mark.png" height="16" width="12" align="top" /> <a href="https://github.com/techpivot/terraform-module-releaser">techpivot/terraform-module-releaser</a></sub></h4>