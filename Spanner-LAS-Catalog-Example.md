
# Spanner LAS Catalog Example

This example demonstrates how to process a LAS catalog using `lidR`, `spanner`, and the `future` package for parallel processing in R.

## Import Libraries
```r
library(lidR)
library(spanner)
library(future)
library(sf)
library(dplyr)
```

## Setup for Parallel Processing

The following sets the number of threads for `lidR` and the number of workers for parallel processing.

```r
# Set the number of threads to use in lidR
set_lidr_threads(2)

# Set the number of workers for parallel processing
plan(multisession, workers = 3)
```

## Read and Configure LAS Catalog

The catalog is read and configured with chunk size and buffer size options for processing.

```r
# Read the catalog
LASfile = system.file("extdata", "DensePatchA.laz", package="spanner")
catalog <- readLAScatalog(LASfile)

# Set catalog options
opt_chunk_size(catalog) <- 10
opt_chunk_buffer(catalog) <- 5
```

## Process Each Chunk in the Catalog

This function processes each chunk of the LAS catalog by classifying ground, normalizing points, classifying and removing noise, and finally extracting tree locations.

```r
# Process each chunk
results <-  process_spanner_ctg <- function(chunk) {
    las <- readLAS(chunk)
    if (lidR::is.empty(las)) return(NULL)

    # Classify ground
    las <- classify_ground(las, csf())

    # Normalize points
    las <- normalize_height(las, tin())

    # Classify and remove noise
    las <- classify_noise(las, ivf(0.25, 3))
    las <- filter_poi(las, Classification != LASNOISE)
    if (lidR::is.empty(las)) return(NULL)

    # Call get_raster_eigen_treelocs on the chunk
    spanner_treeslocs <- get_raster_eigen_treelocs(
      las = las,
      res = 0.05,
      pt_spacing = 0.0254,
      dens_threshold = 0.2,
      neigh_sizes = c(0.333, 0.166, 0.5),
      eigen_threshold = 0.5,
      grid_slice_min = 0.6666,
      grid_slice_max = 2.0,
      minimum_polygon_area = 0.025,
      cylinder_fit_type = "ransac",
      output_location = getwd(),
      max_dia = 0.5,
      SDvert = 0.25,
      n_pts = 20,
      n_best = 25)

    bbox  <- st_bbox(las)
    spanner_treeslocs <- sf::st_crop(spanner_treeslocs, bbox)
    return(spanner_treeslocs)
}
```

## Run the Processing Over the Catalog

Use the following command to process all the chunks in the catalog using the previously defined function.

```r
output <- catalog_apply(catalog, process_spanner_ctg)
```

## Example Output

The result of `catalog_apply` will be a list of tree locations derived from each chunk of the LAS catalog. Use the following command to combine them into one sf object.
```r
combined_output <- do.call(rbind, output)
```