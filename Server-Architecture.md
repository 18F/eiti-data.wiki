The server architecture will be a relatively light-weight Node.js app using [Express].

## Data Sources
The server must know about data sources:

1. Data sources will be needed simply loaded and passed through as template data.
2. Data sources will need to define distinct URL hierarchies, e.g. `/locations/onshore/:state` should only return 200 responses (and include state-specific template data) for entries the `states` data source.
