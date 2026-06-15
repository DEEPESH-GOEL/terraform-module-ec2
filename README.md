# EC2 Module

Provisions a single EC2 instance with standard tags.

## Usage

```hcl
module "web_server" {
  source        = "app.harness.io/YOUR_ACCOUNT/ec2/aws"
  version       = "1.0.0"
  instance_name = "my-server"
  environment   = "dev"
}
```
