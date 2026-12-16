# McCloskeyDataProject
Kaitlyn Schweighart

## Setting Up the Project

1.  Load the tidyverse and the data

``` r
#install.packages("tidyverse")
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.0     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.1     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(ggplot2)

site <- read_csv("../data_clean/SiteLevelData.csv")
```

    Rows: 189 Columns: 4
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (2): Site_ID, Location
    dbl (2): Plot, Station

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
rodent <- read_csv("../data_clean/RodentLevelData.csv")
```

    Rows: 499 Columns: 9
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (8): Rodent_ID, Site_ID, Genus, Species, Mark, Sex, Age, Notes
    dbl (1): Flag

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
capture <- read_csv("../data_clean/CaptureLevelData.csv")
```

    Rows: 499 Columns: 10
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (4): Rodent_ID, Site_ID, Recapture, Notes
    dbl (6): Day, Month, Year, Station, Lab_Cap, Flag

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
seed <- read_csv("../data_clean/SeedLevelData.csv")
```

    New names:
    Rows: 1297 Columns: 18
    ── Column specification
    ──────────────────────────────────────────────────────── Delimiter: "," chr
    (5): Site_ID, Rodent_ID, SeedFamily, SeedGenus, SeedDescription dbl (8): Day,
    Month, Year, Station, SeedLength, MajorWidth, MinorWidth, Flag lgl (5): ...14,
    ...15, ...16, ...17, ...18
    ℹ Use `spec()` to retrieve the full column specification for this data. ℹ
    Specify the column types or set `show_col_types = FALSE` to quiet this message.
    • `` -> `...14`
    • `` -> `...15`
    • `` -> `...16`
    • `` -> `...17`
    • `` -> `...18`

2.  Cleaning up the data sets using concepts from Week 3. When
    downloading the data, I ended up with several “template rows”, or
    blank rows that don’t hold any information. I’m going to remove
    these rows, and we will be left with only rows that contain
    information.

``` r
capture <- capture |> 
  filter(!is.na(Day))

rodent <- rodent |> 
  filter(!is.na(Rodent_ID))
```

3.  One of my goals is to create a summary table that totals up the
    number of seeds per rodent_ID, so I am going to do that here. This
    uses the concepts of aggregation, specifically “split, apply,
    combine”, from Week 4. I am grouping by Site ID and Rodent ID. Since
    some rodents were captured on multiple days and across multiple
    stations, I will not include those in the group_by function.

``` r
samplelevel <- seed |> 
  group_by(Site_ID, Rodent_ID) |> 
  summarise(TotalSeeds = n())
```

    `summarise()` has regrouped the output.
    ℹ Summaries were computed grouped by Site_ID and Rodent_ID.
    ℹ Output is grouped by Site_ID.
    ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ℹ Use `summarise(.by = c(Site_ID, Rodent_ID))` for per-operation grouping
      (`?dplyr::dplyr_by`) instead.

``` r
samplelevel
```

    # A tibble: 59 × 3
    # Groups:   Site_ID [16]
       Site_ID Rodent_ID TotalSeeds
       <chr>   <chr>          <int>
     1 E01     CB001              1
     2 E01     CB004             10
     3 E01     DM003              4
     4 E01     PA001              1
     5 E01     <NA>              21
     6 E02     CB005              1
     7 E02     CB007              2
     8 E02     CB009              2
     9 E02     CP008              3
    10 E03     CB014              3
    # ℹ 49 more rows

The output of this table gives me the total number of seeds per
Heteromyid rodent captured and surveyed in this study.

## Data Visualization (Week 5)

My next goal is to create a plot that will give me some insight to if
different species of Heteromyid rodents consume different numbers of
seeds.

1.  Setting up my data using select (Week 3) and a join (Week 4). I am
    also going to unite my genus and species column into one column
    (Week 6).

``` r
#selecting only the columns that I need here
#I want to put in the full genus and species names rather than relying on Rodent_ID
small_rodent <- rodent |> 
  select(Rodent_ID, Genus, Species)
small_rodent
```

    # A tibble: 219 × 3
       Rodent_ID Genus       Species     
       <chr>     <chr>       <chr>       
     1 CB001     Chaetodipus baileyi     
     2 CB002     Chaetodipus baileyi     
     3 CB003     Chaetodipus baileyi     
     4 CB004     Chaetodipus baileyi     
     5 CP001     Chaetodipus penicillatus
     6 CP002     Chaetodipus penicillatus
     7 CP003     Chaetodipus penicillatus
     8 CP004     Chaetodipus penicillatus
     9 DM001     Dipodomys   merriami    
    10 DM002     Dipodomys   merriami    
    # ℹ 209 more rows

``` r
#joining the sample level df and the selected columns
rodent_samp <- samplelevel |> 
  filter(!is.na(Rodent_ID)) |> 
  left_join(small_rodent, by = "Rodent_ID")
rodent_samp
```

    # A tibble: 56 × 5
    # Groups:   Site_ID [16]
       Site_ID Rodent_ID TotalSeeds Genus       Species     
       <chr>   <chr>          <int> <chr>       <chr>       
     1 E01     CB001              1 Chaetodipus baileyi     
     2 E01     CB004             10 Chaetodipus baileyi     
     3 E01     DM003              4 Dipodomys   merriami    
     4 E01     PA001              1 Perognathus amplus      
     5 E02     CB005              1 Chaetodipus baileyi     
     6 E02     CB007              2 Chaetodipus baileyi     
     7 E02     CB009              2 Chaetodipus baileyi     
     8 E02     CP008              3 Chaetodipus penicillatus
     9 E03     CB014              3 Chaetodipus baileyi     
    10 E03     CP013              1 Chaetodipus penicillatus
    # ℹ 46 more rows

``` r
#creating a summary table for mean seeds per species
seed_mean <- rodent_samp |> 
  group_by(Genus, Species) |> 
  summarise(mean_seeds = mean(TotalSeeds))
```

    `summarise()` has regrouped the output.
    ℹ Summaries were computed grouped by Genus and Species.
    ℹ Output is grouped by Genus.
    ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ℹ Use `summarise(.by = c(Genus, Species))` for per-operation grouping
      (`?dplyr::dplyr_by`) instead.

``` r
seed_mean
```

    # A tibble: 4 × 3
    # Groups:   Genus [3]
      Genus       Species      mean_seeds
      <chr>       <chr>             <dbl>
    1 Chaetodipus baileyi            7.35
    2 Chaetodipus penicillatus      28.7 
    3 Dipodomys   merriami          14.2 
    4 Perognathus amplus           140.  

``` r
#uniting genus and species into one column
seed_mean <- seed_mean |> 
  unite("RodentSpecies", Genus, Species, sep = " ")
seed_mean
```

    # A tibble: 4 × 2
      RodentSpecies            mean_seeds
      <chr>                         <dbl>
    1 Chaetodipus baileyi            7.35
    2 Chaetodipus penicillatus      28.7 
    3 Dipodomys merriami            14.2 
    4 Perognathus amplus           140.  

2.  Now that I have my mean seeds per species, I can create a bar chart
    that shows differences in how many seeds were found per species.

``` r
ggplot(seed_mean, aes(RodentSpecies, mean_seeds, fill = RodentSpecies)) +
  geom_col() +
  labs(x = "Rodent Species",
       y = "Average Number of Seeds Per Sample",
       fill = "Rodent Species") +
  theme_classic() +
  theme(axis.text.x = element_text(angle = 20, hjust = 1))
```

![](McCloskeyDataProject_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
ggsave("Seeds Per Sample Per Rodent Species.jpg", path = "../images/")
```

    Saving 7 x 5 in image

From this bar chart, we can see that *Perognathus amplus* specimens, or
Arizona pocket mice, seemed to have a higher number of seeds stored in
their cheek pouches. Since this species is smaller on average, it’s
interesting that they would have the highest number of seeds. However,
it is important to note that there weren’t many *P. amplus* sampled in
this project. The few that were sampled from just had significantly more
seeds than other rodents sampled.

3.  Now that we know which rodent species had the most seeds contained
    in cheek pouches, I want to explore the different seed families in
    those cheek pouches to see if they preferred one kind of seed over
    others. I’ll use the seed data with the rodent data for this. First,
    I’ll look at the distribution of seed families across all our
    Heteromyid species.

``` r
#joining rodent and seed dfs, uniting rodent genus and species into one column
#creating a new column to count how many seeds of each family rodents collected
rodent_seeds <- seed |> 
  filter(!is.na(Rodent_ID)) |> 
  left_join(small_rodent, by = "Rodent_ID") |> 
  unite("RodentSpecies", Genus, Species, sep = " ") |> 
  count(RodentSpecies, SeedFamily, name = "NumSeeds")
rodent_seeds 
```

    # A tibble: 22 × 3
       RodentSpecies            SeedFamily     NumSeeds
       <chr>                    <chr>             <int>
     1 Chaetodipus baileyi      Cactaceae            55
     2 Chaetodipus baileyi      Fabaceae              5
     3 Chaetodipus baileyi      Plantaginaceae       16
     4 Chaetodipus baileyi      Poaceae              38
     5 Chaetodipus baileyi      Zygophyllaceae       77
     6 Chaetodipus penicillatus Brassicaceae         28
     7 Chaetodipus penicillatus Cactaceae           460
     8 Chaetodipus penicillatus Fabaceae             14
     9 Chaetodipus penicillatus Plantaginaceae       31
    10 Chaetodipus penicillatus Zygophyllaceae       12
    # ℹ 12 more rows

``` r
ggplot(rodent_seeds, aes(SeedFamily, NumSeeds, fill = SeedFamily)) +
  geom_col() +
  facet_wrap(~ RodentSpecies, scales = "free_x") +
  labs(x = "Seed Family",
       y = "Number of Seeds Recorded",
       fill = "Seed Family") +
  theme_classic() +
  theme(axis.text.x = element_text(angle = 20, hjust = 1))
```

![](McCloskeyDataProject_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
ggsave("Seeds Per Family Per Rodent Species.jpg", path = "../images/")
```

    Saving 7 x 5 in image

4.  After looking at the distribution of seed families across all
    species, I’m going to focus on *P. amplus*.

``` r
pa_rodent_seeds <- rodent_seeds |> 
  filter(RodentSpecies == "Perognathus amplus")

ggplot(pa_rodent_seeds, aes(SeedFamily, NumSeeds, fill = SeedFamily)) +
  geom_col() +
  labs(x = "Seed Family",
       y = "Number of Seeds Recorded",
       fill = "Seed Family") +
  theme_classic() +
  theme(axis.text.x = element_text(angle = 20, hjust = 1))
```

![](McCloskeyDataProject_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
ggsave("P. amplus Seeds Per Sample.jpg", path = "../images/")
```

    Saving 7 x 5 in image

By looking at this plot, I can see that a majority of the seeds found in
the cheek pouches of *P. amplus* specimens were in the Plantaginaceae
and Fabaceae families.

## Seed Analysis

Now that I’ve determined *P. amplus* had a higher average number of
seeds in their cheek pouches, and that those seeds were mostly found in
the families Plantaginaceae and Fabaceae, I’d like to look at the sizes
of different seeds found in Heteromyid cheek pouches. If *P. amplus*
specimens are smaller on average, I hypothesize that the plant families
they prefer must have smaller seeds. To check this, I am going to
calculate the volume of seeds using this equation:

$Volume = pi/6 \* SeedLength \* MajorWidth \* MinorWidth$

This equation is adapated from the standard equation for the volume of
an ellipsoid, which is:

$Volume = 4/3pi * a * b * c$ where a, b, and c are semi-axes.

Each value (a, b, and c) are divided by 2 and multiplied by 4/3, giving
us the value of pi/6.

1.  While not explicitly stated in the data, we can assume the seeds
    measurements are in millimeters by comparing them to average seed
    lengths. I will update the column names to reflect these units (Week
    6). I’m also going to remove extra rows from this data frame.

``` r
seed <- seed |> 
  rename(SeedLength_mm = SeedLength, 
         MajorWidth_mm = MajorWidth,
         MinorWidth_mm = MinorWidth)
seed
```

    # A tibble: 1,297 × 18
         Day Month  Year Site_ID Station Rodent_ID SeedLength_mm MajorWidth_mm
       <dbl> <dbl> <dbl> <chr>     <dbl> <chr>             <dbl>         <dbl>
     1    13     6  1975 E06           2 PA002              2.75          1.55
     2    13     6  1975 E06           2 PA002              2.57          1.18
     3    13     6  1975 E06           2 PA002              2.4           1.08
     4    13     6  1975 E06           2 PA002              2.56          1.36
     5    13     6  1975 E06           2 PA002              2.33          1.2 
     6    13     6  1975 E06           2 PA002              2.19          1.04
     7    13     6  1975 E06           2 PA002              2.49          1.22
     8    13     6  1975 E06           2 PA002              2.52          1.09
     9    13     6  1975 E06           2 PA002              2.66          1.14
    10    13     6  1975 E06           2 PA002              2.52          1.17
    # ℹ 1,287 more rows
    # ℹ 10 more variables: MinorWidth_mm <dbl>, SeedFamily <chr>, SeedGenus <chr>,
    #   SeedDescription <chr>, Flag <dbl>, ...14 <lgl>, ...15 <lgl>, ...16 <lgl>,
    #   ...17 <lgl>, ...18 <lgl>

2.  I will now write a function that calculates the seed volume for all
    the seeds in the seed data frame using their length, major width,
    and minor width (Week 11).

``` r
calc_seed_volume <- function(length, majorwidth, minorwidth) {
  volume <- (pi/6) * length * majorwidth * minorwidth
  return(volume)
}
```

3.  I am going to use this function in a mutate function to create a new
    column in the seed data frame for all the volumes calculated.

``` r
seed <- seed |> 
  mutate(SeedVolume_mm3 = calc_seed_volume(
    SeedLength_mm, MajorWidth_mm, MinorWidth_mm
  ), .after = MinorWidth_mm)
seed
```

    # A tibble: 1,297 × 19
         Day Month  Year Site_ID Station Rodent_ID SeedLength_mm MajorWidth_mm
       <dbl> <dbl> <dbl> <chr>     <dbl> <chr>             <dbl>         <dbl>
     1    13     6  1975 E06           2 PA002              2.75          1.55
     2    13     6  1975 E06           2 PA002              2.57          1.18
     3    13     6  1975 E06           2 PA002              2.4           1.08
     4    13     6  1975 E06           2 PA002              2.56          1.36
     5    13     6  1975 E06           2 PA002              2.33          1.2 
     6    13     6  1975 E06           2 PA002              2.19          1.04
     7    13     6  1975 E06           2 PA002              2.49          1.22
     8    13     6  1975 E06           2 PA002              2.52          1.09
     9    13     6  1975 E06           2 PA002              2.66          1.14
    10    13     6  1975 E06           2 PA002              2.52          1.17
    # ℹ 1,287 more rows
    # ℹ 11 more variables: MinorWidth_mm <dbl>, SeedVolume_mm3 <dbl>,
    #   SeedFamily <chr>, SeedGenus <chr>, SeedDescription <chr>, Flag <dbl>,
    #   ...14 <lgl>, ...15 <lgl>, ...16 <lgl>, ...17 <lgl>, ...18 <lgl>

I now have a row of volumes calculated for all of my seeds!

5.  The next step is to actually analyze the different volumes of the
    seeds by family to see which families, on average, have higher
    volumes.

``` r
mean_seed_volume <- seed |> 
  group_by(SeedFamily, SeedGenus) |> 
  summarise(mean_volume = mean(SeedVolume_mm3))
```

    `summarise()` has regrouped the output.
    ℹ Summaries were computed grouped by SeedFamily and SeedGenus.
    ℹ Output is grouped by SeedFamily.
    ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ℹ Use `summarise(.by = c(SeedFamily, SeedGenus))` for per-operation grouping
      (`?dplyr::dplyr_by`) instead.

``` r
mean_seed_volume
```

    # A tibble: 14 × 3
    # Groups:   SeedFamily [8]
       SeedFamily     SeedGenus      mean_volume
       <chr>          <chr>                <dbl>
     1 Asteraceae     Zinnia               1.45 
     2 Brassicaceae   Physaria             0.742
     3 Cactaceae      Carnegiea            1.33 
     4 Cactaceae      Cylindropuntia      17.0  
     5 Cactaceae      Ferocactus           0.560
     6 Cactaceae      Opuntia             18.8  
     7 Fabaceae       Lotus                1.35 
     8 Fabaceae       Parkinsonia         56.7  
     9 Fabaceae       Prosopis            25.0  
    10 Geraniaceae    Erodium              0.778
    11 Geraniaceae    Plantago             1.14 
    12 Plantaginaceae Plantago             0.986
    13 Poaceae        <NA>                 2.89 
    14 Zygophyllaceae Larrea               2.25 

There are a couple of very large mean volumes, so I’m going to take a
closer look to see if there are any non-seeds (such as flowerheads) that
I need to remove from the data in order to get an accurate idea of seed
size.

``` r
seed |> 
  filter(SeedVolume_mm3 > 3)
```

    # A tibble: 118 × 19
         Day Month  Year Site_ID Station Rodent_ID SeedLength_mm MajorWidth_mm
       <dbl> <dbl> <dbl> <chr>     <dbl> <chr>             <dbl>         <dbl>
     1    20     7  1975 E13           2 DM019              4.26          1.47
     2    22     7  1975 E13           5 DM020              5.29          3.49
     3    22     7  1975 E13           5 DM020              5.2           3.73
     4    22     7  1975 E13           5 DM020              5.59          3.54
     5    22     7  1975 E13           5 DM020              5.68          3.98
     6    22     7  1975 E13           5 DM020              5.68          3.81
     7    22     7  1975 E13           5 DM020              4.21          3.41
     8    22     7  1975 E13           5 DM020              5.66          3.7 
     9    24     7  1975 E05           8 DM009              4.07          1.55
    10    30     7  1975 E05           6 DM011              4.84          4.33
    # ℹ 108 more rows
    # ℹ 11 more variables: MinorWidth_mm <dbl>, SeedVolume_mm3 <dbl>,
    #   SeedFamily <chr>, SeedGenus <chr>, SeedDescription <chr>, Flag <dbl>,
    #   ...14 <lgl>, ...15 <lgl>, ...16 <lgl>, ...17 <lgl>, ...18 <lgl>

It seems like our larger seed volumes include mesquite, palo verde,
prickly pear, and others, which are larger seeds and therefore increase
the average volume, so I do not need to remove any measurements from our
data frame.

6.  Now that we have the average seed volumes, we can take a closer look
    at the seeds *P. amplus* specimens were storing and if those seeds
    were, in fact, smaller on average. I’ll do this by once again
    joining our rodent data frame and this seed data frame with the new
    volume column, and then comparing *P. amplus* with other species.

``` r
#joining the dfs, uniting genus/species, and getting rid of unneeded columns

rodent_seed_volume <- seed |> 
  filter(!is.na(Rodent_ID)) |> 
  left_join(rodent, by = "Rodent_ID") |> 
  unite("RodentSpecies", Genus, Species, sep = " ") |> 
  select(-c(Flag.x, Site_ID.y, Mark, Sex, Age, Flag.y, Notes)) |> 
  rename(Site_ID = Site_ID.x)
rodent_seed_volume
```

    # A tibble: 1,271 × 19
         Day Month  Year Site_ID Station Rodent_ID SeedLength_mm MajorWidth_mm
       <dbl> <dbl> <dbl> <chr>     <dbl> <chr>             <dbl>         <dbl>
     1    13     6  1975 E06           2 PA002              2.75          1.55
     2    13     6  1975 E06           2 PA002              2.57          1.18
     3    13     6  1975 E06           2 PA002              2.4           1.08
     4    13     6  1975 E06           2 PA002              2.56          1.36
     5    13     6  1975 E06           2 PA002              2.33          1.2 
     6    13     6  1975 E06           2 PA002              2.19          1.04
     7    13     6  1975 E06           2 PA002              2.49          1.22
     8    13     6  1975 E06           2 PA002              2.52          1.09
     9    13     6  1975 E06           2 PA002              2.66          1.14
    10    13     6  1975 E06           2 PA002              2.52          1.17
    # ℹ 1,261 more rows
    # ℹ 11 more variables: MinorWidth_mm <dbl>, SeedVolume_mm3 <dbl>,
    #   SeedFamily <chr>, SeedGenus <chr>, SeedDescription <chr>, ...14 <lgl>,
    #   ...15 <lgl>, ...16 <lgl>, ...17 <lgl>, ...18 <lgl>, RodentSpecies <chr>

7.  Next, I’ll create a summary table of seed volumes by species to
    compare.

``` r
rodent_seed_volume |> 
  group_by(RodentSpecies) |> 
  summarise(mean_seed_volume_per_species = mean(SeedVolume_mm3))
```

    # A tibble: 4 × 2
      RodentSpecies            mean_seed_volume_per_species
      <chr>                                           <dbl>
    1 Chaetodipus baileyi                             3.31 
    2 Chaetodipus penicillatus                        2.81 
    3 Dipodomys merriami                              5.26 
    4 Perognathus amplus                              0.894

Looking at this summary table, we can see that *P. amplus* specimens
did, on average, have seeds of smaller volumes in their cheek pouches.

7.  Let’s compare it visually now!

``` r
ggplot(rodent_seed_volume, aes(SeedFamily, SeedVolume_mm3, color = SeedFamily)) +
  geom_boxplot() +
  geom_jitter(alpha = 0.5) +
  facet_wrap(~ RodentSpecies, scales = "free_x") +
  labs(x = "Seed Family",
       y = "Seed Volume (mm3)",
       color = "Seed Family") +
  theme_classic() +
  theme(axis.text.x = element_text(angle = 20, hjust = 1))
```

![](McCloskeyDataProject_files/figure-commonmark/unnamed-chunk-16-1.png)

``` r
ggsave("Seed Volume Per Family Per Rodent Species.jpg", path = "../images/")
```

    Saving 7 x 5 in image

This may not by the most organized plot to look at, but the fact that we
cannot see the boxplots for *P. amplus* is a good indication that,
compared to other species, these specimens are not storing large seeds
in their cheek pouches. However, they are storing a wider variety of
seed families, as they have 7 families represented, while other rodent
species only recorded 5 families.

## Other Things to Look At

I have a couple other things I would like to take a look at in this
data!.

1.  Let’s look at how many rodents made up this study.

``` r
rodent |>  
  distinct()
```

    # A tibble: 219 × 9
       Rodent_ID Site_ID Genus       Species      Mark  Sex   Age       Flag Notes
       <chr>     <chr>   <chr>       <chr>        <chr> <chr> <chr>    <dbl> <chr>
     1 CB001     E01     Chaetodipus baileyi      LF1   M     Adult       NA <NA> 
     2 CB002     E01     Chaetodipus baileyi      RF1   M     <NA>        NA <NA> 
     3 CB003     E01     Chaetodipus baileyi      LF2   <NA>  Juvenile    NA <NA> 
     4 CB004     E01     Chaetodipus baileyi      LF4   <NA>  Juvenile    NA <NA> 
     5 CP001     E01     Chaetodipus penicillatus UM1   F     <NA>        NA <NA> 
     6 CP002     E01     Chaetodipus penicillatus RF4   F     Adult       NA <NA> 
     7 CP003     E01     Chaetodipus penicillatus LF2   M     Adult       NA <NA> 
     8 CP004     E01     Chaetodipus penicillatus LF3   M     Adult       NA <NA> 
     9 DM001     E01     Dipodomys   merriami     LF1   F     Adult       NA <NA> 
    10 DM002     E01     Dipodomys   merriami     RF2   F     Adult       NA <NA> 
    # ℹ 209 more rows

There are 219 rows in the rodent data frame and 219 rows in the tibble
produced, which means that we have 219 distinct rodents!

2.  What is the distribution of rodent species across different
    locations (Saguaro National Monument East vs West)?

``` r
site <- site |> 
  unique()
```

``` r
rodent_site <- rodent |> 
  left_join(site, by = "Site_ID") |> 
  unite("RodentSpecies", Genus, Species, sep = " ") |> 
  count(Location, RodentSpecies, name = "NumRodents")
```

    Warning in left_join(rodent, site, by = "Site_ID"): Detected an unexpected many-to-many relationship between `x` and `y`.
    ℹ Row 1 of `x` matches multiple rows in `y`.
    ℹ Row 1 of `y` matches multiple rows in `x`.
    ℹ If a many-to-many relationship is expected, set `relationship =
      "many-to-many"` to silence this warning.

``` r
ggplot(rodent_site, aes(RodentSpecies, NumRodents, fill = RodentSpecies)) +
  geom_col() +
  facet_wrap(~ Location, scales = "free_y") +
  labs(x = "Rodent Species",
       y = "Number of Rodents",
       fill = "Rodent Species") +
  theme_classic() +
  theme(axis.text.x = element_blank())
```

![](McCloskeyDataProject_files/figure-commonmark/unnamed-chunk-20-1.png)

``` r
ggsave("Rodent Species By Location.jpg", path = "../images/")
```

    Saving 7 x 5 in image

For this plot, I freed the y-axis scales because SNM West had
significantly less rodents sampled, and I wanted to compare the
distribution of species across the two locations. Chaetodipus baileyi
was the most common rodent trapped in SNM East, but wasn’t captured very
often in SNM West.

3.  How many recaptures were there, and was one species more likely to
    be recaptured than others?

``` r
rodent_capture <- rodent |> 
  left_join(capture, by = "Rodent_ID") |> 
  unite("RodentSpecies", Genus, Species, sep = " ")
rodent_capture
```

    # A tibble: 324 × 17
       Rodent_ID Site_ID.x RodentSpecies      Mark  Sex   Age   Flag.x Notes.x   Day
       <chr>     <chr>     <chr>              <chr> <chr> <chr>  <dbl> <chr>   <dbl>
     1 CB001     E01       Chaetodipus baile… LF1   M     Adult     NA <NA>       12
     2 CB001     E01       Chaetodipus baile… LF1   M     Adult     NA <NA>        4
     3 CB002     E01       Chaetodipus baile… RF1   M     <NA>      NA <NA>       25
     4 CB003     E01       Chaetodipus baile… LF2   <NA>  Juve…     NA <NA>        6
     5 CB004     E01       Chaetodipus baile… LF4   <NA>  Juve…     NA <NA>        6
     6 CB004     E01       Chaetodipus baile… LF4   <NA>  Juve…     NA <NA>       24
     7 CP001     E01       Chaetodipus penic… UM1   F     <NA>      NA <NA>       28
     8 CP002     E01       Chaetodipus penic… RF4   F     Adult     NA <NA>       15
     9 CP003     E01       Chaetodipus penic… LF2   M     Adult     NA <NA>       12
    10 CP003     E01       Chaetodipus penic… LF2   M     Adult     NA <NA>       15
    # ℹ 314 more rows
    # ℹ 8 more variables: Month <dbl>, Year <dbl>, Site_ID.y <chr>, Station <dbl>,
    #   Recapture <chr>, Lab_Cap <dbl>, Flag.y <dbl>, Notes.y <chr>

``` r
rodent_capture |> 
  filter(Recapture == "Y") |> 
  group_by(RodentSpecies) |> 
  summarise(NumRecap = n())
```

    # A tibble: 7 × 2
      RodentSpecies            NumRecap
      <chr>                       <int>
    1 Chaetodipus baileyi            33
    2 Chaetodipus penicillatus       20
    3 Dipodomys merriami             22
    4 Neotoma albigula                6
    5 Onychomys torridus              6
    6 Perognathus amplus              8
    7 Peromyscus eremicus            10

*C. baileyi, Dipodomys merriami,* and *C. penicillatus* were much more
likely to be recaptured than other species, which makes sense because
they were among the most frequent species sampled in this project.
