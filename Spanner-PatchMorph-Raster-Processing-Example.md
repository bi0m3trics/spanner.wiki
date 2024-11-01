# Spanner PatchMorph Raster Processing Example

This script demonstrates the process of manipulating and visualizing rasters using `spanner` library's patch morphology functionalities. The example includes setting up suitability levels, gap and spur distances, processing rasters, and visualizing the results.

## Import Library
```r
library(spanner)
```

## Set the Input Raster Path

The input raster is set using the `system.file` function to point to an example raster within the `spanner` package.

```r
# Set the path to the input raster and read it as a terra::rast
r <- system.file("extdata", "FtValleyClipCHM.tif", package="spanner")
r <- terra::rast(r)
```
![image](https://github.com/user-attachments/assets/c3990fe2-e099-448d-aad2-c95e272a356d)

## Define Parameters

Set the suitability levels, gap distances, and spur distances to define the conditions for patch morphology analysis.

```r
# Define the suitability levels, gap distances, and spur distances
suitList <- c(-Inf, 2, Inf)
gapList <- seq(2, 10, by = 2)
spurList <- seq(2, 10, by = 2)
```

### Explanation of Parameters:
- **`suitList`**: Suitability levels defining thresholds for raster processing.
- **`gapList`**: Range of gap distances in the raster.
- **`spurList`**: Range of spur distances.

## Process the Rasters

This function processes the rasters based on the patchmorph parameters defined above.

```r
# Process the rasters based on the patchmorph parameters
rasters <- process_rasters_patchmorph(r, suitList, gapList, spurList)
```
## Visualize Processed Rasters

You can plot a specific raster from the result using its name, as shown below.

```r
# Plot the raster named "suit_2_gap_2_spur_10"
plot_raster_by_name(rasters, "suit_2_gap_2_spur_10")
```
![image](https://github.com/user-attachments/assets/ea76c63e-d4e0-4ff9-97c6-1837dcad6759)

## Summing Rasters by Suitability

This function generates a list of summed rasters based on suitability levels.

```r
# Get a list of summed rasters
rSumList <- sum_rasters_by_suitability(rasters, suitList)
```

## Plot Summed Rasters

You can plot a specific summed raster by its name.

```r
# Plot the raster named "suit_2_sum"
plot_raster_by_name(rSumList, "suit_2_sum")
```
![image](https://github.com/user-attachments/assets/47823ace-c2ab-492f-b81b-094bea460697)