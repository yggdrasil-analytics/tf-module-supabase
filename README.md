# tf-module-supabase

Terraform module that deploys Supabase for database hosting.

This is a reusable module. Another Terraform project calls it and supplies the inputs.

## Usage

```hcl
module "supabase" {
  source = "git::https://github.com/yggdrasil-analytics/tf-module-supabase.git"
}
```

Pin the source with `?ref=<tag>` so callers get a fixed version rather than whatever is on `main`.
