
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

