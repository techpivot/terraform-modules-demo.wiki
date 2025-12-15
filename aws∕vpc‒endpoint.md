# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_vpc_endpoint" {
  source = "git::ssh://git@github.com/techpivot/terraform-modules-demo.git?ref=aws/vpc-endpoint/v1.1.8"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 5.49 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 5.49 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_security_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_security_group_rule.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_vpc_endpoint.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_endpoint) | resource |
| [aws_vpc_endpoint_service.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/vpc_endpoint_service) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_endpoints"></a> [endpoints](#input\_endpoints) | A map of interface and/or gateway endpoints containing their properties and configurations | `any` | `{}` | no |
| <a name="input_security_group_description"></a> [security\_group\_description](#input\_security\_group\_description) | Description of the security group created | `string` | `null` | no |
| <a name="input_security_group_ids"></a> [security\_group\_ids](#input\_security\_group\_ids) | Default security group IDs to associate with the VPC endpoints | `list(string)` | `[]` | no |
| <a name="input_security_group_name"></a> [security\_group\_name](#input\_security\_group\_name) | Name to use on security group created. Conflicts with `security_group_name_prefix` | `string` | `null` | no |
| <a name="input_security_group_name_prefix"></a> [security\_group\_name\_prefix](#input\_security\_group\_name\_prefix) | Name prefix to use on security group created. Conflicts with `security_group_name` | `string` | `null` | no |
| <a name="input_security_group_rules"></a> [security\_group\_rules](#input\_security\_group\_rules) | Security group rules to add to the security group created | `any` | `{}` | no |
| <a name="input_security_group_tags"></a> [security\_group\_tags](#input\_security\_group\_tags) | A map of additional tags to add to the security group created. Bump 2 | `map(string)` | `{}` | no |
| <a name="input_subnet_ids"></a> [subnet\_ids](#input\_subnet\_ids) | Default subnets IDs to associate with the VPC endpoints | `list(string)` | `[]` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | A map of tags to use on all resources | `map(string)` | `{}` | no |
| <a name="input_timeouts"></a> [timeouts](#input\_timeouts) | Define maximum timeout for creating, updating, and deleting VPC endpoint resources | `map(string)` | `{}` | no |
| <a name="input_vpc_id"></a> [vpc\_id](#input\_vpc\_id) | The ID of the VPC in which the endpoint will be used | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_endpoint_arn"></a> [endpoint\_arn](#output\_endpoint\_arn) | VPC endpoint arns |
| <a name="output_endpoints"></a> [endpoints](#output\_endpoints) | Array containing the full resource object and attributes for all endpoints created |
| <a name="output_security_group_arn"></a> [security\_group\_arn](#output\_security\_group\_arn) | Amazon Resource Name (ARN) of the security group |
| <a name="output_security_group_id"></a> [security\_group\_id](#output\_security\_group\_id) | ID of the security group |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.8` (2025-12-15)

- :twisted_rightwards_arrows:**[PR #17](https://github.com/techpivot/terraform-modules-demo/pull/17)** - chore: update terraform-module-releaser to v1.8.0 in workflow

## `v1.1.7` (2025-12-15)

- :twisted_rightwards_arrows:**[PR #16](https://github.com/techpivot/terraform-modules-demo/pull/16)** - test: testing against updated action

## `v1.1.6` (2025-12-15)

- :twisted_rightwards_arrows:**[PR #14](https://github.com/techpivot/terraform-modules-demo/pull/14)** - chore: update actions/checkout to v5 and add documentation for endpoints

## `v1.1.5` (2025-02-26)

- :twisted_rightwards_arrows:**[PR #12](https://github.com/techpivot/terraform-modules-demo/pull/12)** - test: debugging outputs with changed module
- chore: update terraform-module-releaser to v1.4.1 and add debug outputs; modify security group tags description

## `v1.1.4` (2025-02-26)

- [PR #11](https://github.com/techpivot/terraform-modules-demo/pull/11) - fix: improve vpc-enpoint variable
- fix: improve vpc-enpoint variable<br><br>This is a test to bump the version and ensure the wiki link is correct.

## `v1.1.3` (2024-10-17)

- [PR #8](https://github.com/techpivot/terraform-modules-demo/pull/8) - fix: bump aws version

## `v1.1.2` (2024-10-17)

- [PR #7](https://github.com/techpivot/terraform-modules-demo/pull/7) - fix: bump vpc-endpoint version

## `v1.1.1` (2024-10-15)

- [PR #6](https://github.com/techpivot/terraform-modules-demo/pull/6) - chore: bump AWS required provider version

## `v1.1.0` (2024-10-09)

- [PR #2](https://github.com/techpivot/terraform-modules-demo/pull/2) - feat: update required Terraform version and add VPC endpoint ARN output
- feat: add new output for VPC endpoint ARN

## `v1.0.0` (2024-10-09)

- [PR #1](https://github.com/techpivot/terraform-modules-demo/pull/1) - docs: update readme with demo notice