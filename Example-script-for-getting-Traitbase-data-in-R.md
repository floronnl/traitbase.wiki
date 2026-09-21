## Examples: Accessing Traitbase API using base R

_Last updated on **21 Sept 2026** by **Nick van Doormaal (FLORON)**_  
_Contact: [nick.vandoormaal@floron.nl](mailto:nick.vandoormaal@floron.nl)_

---

### Open Access Endpoint

Below is a simple example showing how to retrieve data from Traitbase for endpoints where no API key is required.

```r
## Define query parameters
my_habitat_class <- "beheertype"

## Define the endpoint with query parameters
url <- paste0(
  "https://www.traitbase.nl/api/habitatClassesTaxa/habitatTaxa?habitatClassification=", my_habitat_class)

## Read the CSV response directly from the API
habitatcodes_df <- read.csv2(url)

## Show first rows
head(habitatcodes_df)
```

---

### Endpoint Requiring an API Key

Some endpoints require authentication using an API key.
Here’s how you can call such an endpoint using the httr package
(although using httr2 is recommended for newer projects):

```r
require(httr)

## Set API-key
my_api_key <- "YOUR_API_KEY" ## Replace 'YOUR_API_KEY' with your actual API-Key from Verspreidingsatlas.nl

## Set query parameters
### In this example we request all records for vascular plants (vaatplanten) categorised as a 'SNL Soort'.
query <- list(taxonGroup = "Vaatplanten", taxonCategory = "snlsoort")

## Define the endpoint with query parameters
url <- "https://www.traitbase.nl/api/habitatClassesTaxa"
response <- GET(url, add_headers(`X-API-KEY` = my_api_key), query = query)

## Read the CSV response directly from the API
habitat_taxa <- read.csv2(text = content(response, "text", encoding = "UTF-8"))

## Show first rows
head(habitat_taxa)
```

---
### Practical example 1: Obtaining taxa for EU-habitat classes.

The Traitbase-API makes it easy to request, identify and visualise data relevant for the EU-habitats and associated taxa. In this example, we retreive the data from the 'Associated taxa per EU habitat class'-endpoint to create a quick overview of the number of taxa and taxa groups per habitat class.

```r
## Define the endpoint with query parameters.
### For example, if you only want the data for only one taxa group, you could add 'taxonGroup=V' (for vascular plants).
url <- paste0("https://www.traitbase.nl/api/euHabitatTaxa?")

## Read the CSV response directly from the API
eu_taxa_df <- read.csv2(url)
```
We now have all the data on EU habitat classes and the associated taxa! Next, we can count the number of taxa and taxa groups per habitat class
```r
## Filter for only accepted names and taxon with a valid threat status
taxa_clean <- subset(taxa_df, isAcceptedName == -1 & nchar(threatStatus) > 0)
```

---
### Practical example 2: Visualising threat status per taxa group.

By using the Traitbase-API, it is easy to request and obtain relevant habitat or taxa data that can directly be used to make quick plots and other visualisations. In this example, we retreive We use the ggplot2-package to create these plots.

```r
## Define the endpoint with optional query parameters.
### For example, if you only want the data for only one taxa group, you could add 'taxonGroup=V' (for vascular plants).
url <- paste0("https://www.traitbase.nl/api/taxa?")

## Read the CSV response directly from the API
taxa_df <- read.csv2(url)
```

We now have all data we need! Next, we would filter the dataset so that it only includes accepted taxa with a known treat status.
```r
## Filter for only accepted names and taxon with a valid threat status
taxa_clean <- subset(taxa_df, isAcceptedName == -1 & nchar(threatStatus) > 0)
```

We can now start with summarising and visualising the results.
Let's first create a contingency table first to see the actual numbers.

```r
## Make contingency table of taxon group and threat status
xtabs(~ threatStatus + taxaGroup, data = taxa_clean)
```
And now a facetted plot where we visualise the total number of every threat status category per taxa group.
```r
## Load ggplot2-package
require(ggplot2)

ggplot(data = taxa_clean, aes(x = threatStatus)) +
  geom_bar(stat = "count") +
  facet_wrap(~taxaGroup) +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```
<img width="1000" height="500" alt="Plot of threat status by taxa group" src="https://github.com/user-attachments/assets/3a9f176f-318c-45b9-a72f-64a85ca3fde6" />

---

### Practical example: Calculating Ellenberg-values for a number of taxon
Another common use-case might to find traits for a number of taxon and to find the mean value for that particular group. 
In this example, we show how to obtain the Ellenberg-values for a small group of taxon and calculate the mean value. We create a simple function to obtain the Ellenberg-values for every species of interest. Please note that for this endpoint a valid API-key is necessary.

```r
require(httr)

## Define the API-key
my_api_key <- "YOUR_API_KEY"

## Define the taxon ids
all_taxon_ids <- c(26, 35, 498, 991)

## Define the Ellenberg-variables we're interested in
ellenberg_variables <- c("ellenberg_zuurgraad", "ellenberg_temperatuur")
ellenberg_variables <- paste0(ellenberg_variables, collapse = "|")

# Define base URL
api_base <- "https://www.traitbase.nl/api/traits/traitsSingleTaxon"

# Define function to fetch and process trait data
get_taxon_traits <- function(my_taxon_id) {
  
  # Define query
  query <- list(taxonId = my_taxon_id)

  # Define the endpoint with query parameters
  api_base <- "https://www.traitbase.nl/api/traits/traitsSingleTaxon"
  response <- GET(api_base, add_headers(`X-API-KEY` = my_api_key), query = query)
  
  # Read the CSV response directly from the API
  df <- read.csv2(text = content(response, "text", encoding = "UTF-8"))
  
  # Keep only columns with 'ellenberg' + add taxon_id column
  df$taxonId <- my_taxon_id
  df <- df[, grepl(ellenberg_variables, names(df)) | names(df) == "taxonId", drop = FALSE]
  
  return(df)
}

# Loop over all IDs and combine results
taxon_traits_list <- lapply(all_taxon_ids, get_taxon_traits)
taxon_traits <- do.call(rbind, taxon_traits_list)

# Get the mean value of the Ellenberg variables
colMeans(taxon_traits[, grepl(ellenberg_variables, names(taxon_traits))])
