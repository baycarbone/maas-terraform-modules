# How to exclude a unit from a stack

The [`maas-deploy`](../../units/maas-deploy/terragrunt.hcl) and [`maas-config`](../../units/maas-config/terragrunt.hcl) units both contain a Terragrunt [`exclude`](https://docs.terragrunt.com/reference/hcl/blocks#exclude) block that is controlled by an `exclude` value:

```hcl
exclude {
  if      = coalesce(try(values.exclude, null), false)
  actions = ["all"]
}
```

By default, `exclude` is `false` and the unit runs as usual. When `exclude = true` is set in the unit's `values`, Terragrunt skips the unit for all commands (`plan`, `apply`, `destroy`, etc.) run across the stack.

This is typically useful when you are not yet sure whether you need a unit. You can keep it in your `terragrunt.stack.hcl`, configured and ready to go, and enable it later without rewriting the stack. For example, you can deploy MAAS with `maas-deploy` first, and leave the `maas-config` unit excluded until you have decided how MAAS should be configured.

## Prerequisites

- Ensure you have met all [prerequisites](../../README.md#prerequisites) in the root README.
- A stack file, for example one of the [example stacks](../../examples/stacks/README.md).

## Exclude a unit

Add `exclude = true` to the `values` of the unit you want to skip. For example, to exclude `maas_config`:

```diff
 unit "maas_config" {
   source = "git::https://github.com/canonical/charmed-maas-terraform-deployment.git//units/maas-config?ref=main"

   path = "maas-config"

   values = {
+    // Skip this unit when running the stack
+    exclude = true
+
     module_ref = "main"

     // Dependencies
     maas_deploy_path = "../maas-deploy"
   }
 }
```

Then generate and run the stack as usual:

```bash
terragrunt stack generate
terragrunt stack run apply
```

Terragrunt reports the unit as excluded and does not run it.

## Fill in the mandatory values

Excluding a unit does **not** stop Terragrunt from parsing it. The unit's `terragrunt.hcl` is still evaluated, and the values passed to it are still validated. If a mandatory value is missing, the stack run fails even though the unit is excluded.

You therefore need to fill in at least the mandatory values of an excluded unit:

| Unit          | Mandatory values                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------- |
| `maas-deploy` | `module_ref` (or `module_source`), and `juju_bootstrap_path` (or `juju_controller`)              |
| `maas-config` | `module_ref` (or `module_source`), and `maas_deploy_path` (or `maas`)                            |

For example, a minimal excluded `maas_config` unit looks like this:

```hcl
unit "maas_config" {
  source = "git::https://github.com/canonical/charmed-maas-terraform-deployment.git//units/maas-config?ref=main"

  path = "maas-config"

  values = {
    exclude = true

    module_ref = "main"

    // Dependencies
    maas_deploy_path = "../maas-deploy"
  }
}
```

Optional values can be left out, or kept commented out, until you decide to include the unit.

## Include the unit again

When you are ready to deploy the unit, remove the `exclude` value (or set it to `false`), complete the remaining values you need, and run the stack again:

```bash
terragrunt stack generate
terragrunt stack run apply
```

> [!WARNING]
> Excluding a unit that has already been applied does not destroy its resources. Since the exclusion applies to all actions, the unit is also skipped by `terragrunt stack run destroy`. Remove the exclusion before destroying the stack if you want the unit's resources to be destroyed too.
