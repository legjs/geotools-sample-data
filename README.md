# geotools.cc sample point clouds

Synthetic LAS sample files for testing LiDAR conversion workflows and the [geotools.cc](https://geotools.cc) browser-based tools. All files are fully synthetic - generated programmatically, containing no real-world survey data.

Every file can be processed without upload at [geotools.cc/tools/pointcloud](https://geotools.cc/tools/pointcloud/) - conversion runs locally in your browser.

## Samples

| File | Points | LAS version | Point format | Fields of interest | Size |
|---|---|---|---|---|---|
| `sample-data/synthetic-terrain-150k.las` | 150,000 | 1.2 | 1 | intensity, classification, GPS time | 4.2 MB |
| `sample-data/pointcloud-batch-1.las` | 2,500 | 1.2 | 1 | intensity, classification, GPS time | 70 KB |
| `sample-data/pointcloud-batch-2.las` | 2,500 | 1.2 | 1 | intensity, classification, GPS time | 70 KB |
| `sample-data/pointcloud-batch-3.las` | 2,500 | 1.2 | 1 | intensity, classification, GPS time | 70 KB |

All files carry the full standard PDRF 1 field set (x, y, z, intensity, return number, number of returns, classification, classification flags, scan direction, edge of flight line, scan angle, user data, point source id, GPS time). No coordinate reference system is embedded - coordinates are synthetic planar values.

## Quick start

1. Open [geotools.cc/tools/pointcloud](https://geotools.cc/tools/pointcloud/)
2. Drop in `synthetic-terrain-150k.las` - the header report shows point count, bounds and fields
3. Convert to LAS, CSV (with intensity / classification columns) or XYZ

The three batch files are handy for testing multi-file conversion flows and scripted pipelines.

## License

The sample data is released under [CC BY 4.0](LICENSE). Attribution appreciated: a link to [geotools.cc](https://geotools.cc).
