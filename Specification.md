# Specifying a Multiclass Density Map

## Version

In our paper, we provided some shortened examples of MDM specifications.
Those specifications will work, but we made an improved grammar for specifications with better readability.
We will use the new one for explanation but also provide some details on the old one.

## Specification Example
Here is a huge example of an MDM specificaiton:

```json
{
    "data": { 
        "url": "census.snappy_data.json"
    },
    "style": {
        "classes": [
            {
                "name": "w",
                "alias": "White",
                "color0": "White",
                "color1": "Blue"
            },
            {
                "name": "h",
                "alias": "Hispanic",
                "color0": "White",
                "color1": "Orange"
            },
            {
                "name": "a",
                "alias": "Asian",
                "color0": "White",
                "color1": "Red"
            },
            {
                "name": "b",
                "alias": "Black",
                "color0": "White",
                "color1": "Green"
            },
            {
                "name": "o",
                "alias": "Other",
                "color0": "White",
                "color1": "Brown"
            },
        ],
        "scale": {
            "type": "log"
        }
    },
    "assembly": {
        "mix": "mean",
    }
}
```

### Type `Specification`

| Property | Type | Description |
| - | - | -
| data | [`DataSpec`](#type-dataspec) | Specify the location of a schema file and data buffers |

### Type `DataSpec`

`DataSpec` specifies the location of data buffers that are generated in the binning stage (the first stage in our model, see <https://github.com/e-/Multiclass-Density-Maps/tree/master/data> for how to use our scripts to convert your data to data buffers)
After running the scripts, a dataset with `N` classes is converted to `N + 1` files which are one schema file (e.g., `census.snappy_data.json` in the above example) and `N` data buffers, one for each class.

These files must be located in the same directory, and the schema file must be referenced by its name (e.g., `census.snappy_data.json`) not by the full path to it (e.g., `/my/data/census.snappy_data.json`). The prefix of the path will later be provided when you load the schema file (e.g., `spec.load('/my/data').then(...)`).

| Property | Type | Description |
| - | - | - |
url | string | The name of a schema file (not the full path to it!)


