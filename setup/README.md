# Setup Restyle

Install the restyle CLI.

<!-- action-docs-usage source="action.yml" project="restyled-io/actions/setup" version="v4" -->

## Usage

```yaml
- uses: restyled-io/actions/setup@v4
  with:
    version:
    # Restyler version to install, if empty latest is used
    #
    # Required: false
    # Default: ""

    tag:
    # Deprecated, use version
    #
    # Required: false
    # Default: ""
```

<!-- action-docs-usage source="action.yml" project="restyled-io/actions/setup" version="v4" -->

<!-- action-docs-inputs source="action.yml" -->

## Inputs

| name      | description                                                 | required | default |
| --------- | ----------------------------------------------------------- | -------- | ------- |
| `version` | <p>Restyler version to install, if empty latest is used</p> | `false`  | `""`    |
| `tag`     | <p>Deprecated, use version</p>                              | `false`  | `""`    |

<!-- action-docs-inputs source="action.yml" -->

<!-- action-docs-outputs source="action.yml" -->

## Outputs

| name | description |
| ---- | ----------- |

<!-- action-docs-outputs source="action.yml" -->
