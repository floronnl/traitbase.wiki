## Examples: Accessing Traitbase API using R

_Last updated on **14 Oct 2025** by **Nick van Doormaal (FLORON)**_  
_Contact: [nick.vandoormaal@floron.nl](mailto:nick.vandoormaal@floron.nl)_

---

### Open Access Endpoint

Below is a simple example showing how to retrieve data from Traitbase without an API key.

```r
## Define query parameters
my_taxon_group <- "R"
my_threat_status <- "KW"

## Define the endpoint with query parameters
url <- paste0(
  "https://www.traitbase.nl/api/taxa?taxonGroup=", my_taxon_group,
  "&threatStatus=", my_threat_status)

## Read the CSV response directly from the API
taxa_df <- read.csv2(url)

## Show the first rows
head(taxa_df)
```

---

### Endpoint Requiring an API Key

Some endpoints require authentication using an API key.
Here’s how you can call such an endpoint using the httr package
(although using httr2 is recommended for newer projects):

```r
require(httr)

## Set API-key
my_api_key <- "YOUR_API_KEY"

## Set query parameters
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

### Practical example: Visualising threat status per taxa group.

With Traitbase, it is now easy to obtain data that can then be used to make quick plots and other visualisations.
In this example, we retreive the data with threat status per taxa group and turn that into a facet plot. We use the ggplot2-package to create the plots.

```r
## Load ggplot2-package
require(ggplot2)

## Define the endpoint with optional query parameters.
### For example, if you only want the data for only one taxa group, you could add 'taxonGroup=V' (for vascular plants).
url <- paste0("https://www.traitbase.nl/api/taxa?")

## Read the CSV response directly from the API
taxa_df <- read.csv2(url)
```

Now we have all data we need! However, we still have to subset the obtained data so that it only includes accepted taxa and where the threat status is known.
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
ggplot(data = taxa_clean, aes(x = threatStatus)) +
  geom_bar(stat = "count") +
  facet_wrap(~taxaGroup) +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```
 ![plot showing the number of threat status categories per taxa group]
<img width="1920" height="1009" alt="barplot" src="https://github.com/user-attachments/assets/7b04ed90-5bbd-493b-902f-21a9209ba9c7" />
