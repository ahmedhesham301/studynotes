
## Install a Helm Chart
```bash
helm install <RELEASE_NAME> <CHART>
```
## View Chart Metadata
```bash
helm show chart <CHART>
```

## View Default Chart Values
```bash
helm show values <CHART>
```

## View User-Supplied Values
```bash
helm get values <RELEASE_NAME>
```
To include all values (both user-defined and chart defaults): add `-a` or `--all`
To get values for previous revisions: add `--revesion <REVSION_NO` 
## View Rendered Kubernetes Manifests
Renders the chart templates into Kubernetes manifests without applying them to the cluster.

```bash
helm template <RELEASE_NAME> <CHART>
```

Common options:
- `-f, --values <FILE>` - Use one or more custom values files.
- `--set key=value` - Override values from the command line.
- `--debug` - Show additional debugging information.
- `--output-dir <DIR>` - Write the rendered manifests to files instead of stdout.

Example:
```bash
helm template my-nginx bitnami/nginx \
    -f values.yaml \
    --set service.type=LoadBalancer
```

## View the Manifest of an Installed Release
Displays the exact Kubernetes manifests that Helm rendered and installed for an existing release.

```bash
helm get manifest <RELEASE_NAME>
```

Useful for:
- Verifying what was actually deployed.
- Comparing deployed resources with the chart.
- Debugging rendered templates after installation.
## Setting Custom Values for Charts
### Using CLI Flags
```bash
helm install <RELEASE_NAME> <CHART> \
    --set "path=value"\
    --set "path=value"
```

### Using a Values File
```bash
helm install <RELEASE_NAME> <CHART> -f custom-values.yaml
```

# Upgrading Releases
## Reuse Existing Values During Upgrade
>Use the `--reuse-values` flag to keep the current release values and merge them with the new ones provided during the upgrade.
```bash
helm upgrade <RELEASE_NAME> <CHART> --reuse-values
```
`--rollback-on-failure` Automatically rolls back the release if the upgrade fails.
`--cleanup-on-fail` Deletes newly created resources if the upgrade fails.
`--debug` Enables verbose output for troubleshooting.
`--timeout` Sets how long Helm waits for Kubernetes operations to complete before failing.
# Rolling back
```bash
helm rollback <RELEASE_NAME> <REVISION_NUMBER>
```

