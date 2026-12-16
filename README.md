# Schweighart_FinalProject

## Data Wrangling final project repo

This is the repository for my final project in Data Wrangling which doubles as my independent study!

This data comes from several studies performed in the 1970s. It contains data about rodents in Saguaro National Monument, both East and West. There is a second set of data that documented the contents of seed pouches for certain rodents captured in the first study.

I currently have 4 sub-directories, including a code folder, data_raw and data_clean folders, and an images folder. Data_raw contains .csv files that need to be cleaned, while data_clean only contains data that is ready to be worked with. The images folder will hold any plots I make using this data.

## Decisions

This data came from two large data sets, which were each part of a larger capture effort. I chose to separate these data into five separate tables for clarity. These tables are at the site, rodent, capture, seed, and sample levels.

When separating these tables, I assigned different identifiers, Site_ID and Rodent_ID to use consistently across the different tables.

The Site_ID column identifies the location (Saguaro National Monument East/West) and the plot number at which the rodent was captured. The station number was not included in the Site_ID column because the Location/Plot determined what researchers considered one unique rodent, while the same rodent could be found at several different stations.

The Rodent_ID column gives a unique identifier to each rodent. These IDs are based on genus, species, and mark (appeared to be missing toes), as well as location and plot (Site_ID). The date the rodents were captured and the station had no impact on assigning rodent IDs. There was also one instance of the same species of rodent was found at the same location and plot with the same mark, but one was a male and one was a female. These rodents (DM024 and DM026) have different IDs with sex as the only unique feature.

## Data Sets

Using the content covered in Week 1, I have divided my raw data into 4 different levels:

\- Site Level: Information on each site, including site ID, location, plot, and station

\- Rodent Level: Information on each rodent including rodent ID, site ID, genus, species, mark, sex, and age, as well as any flags that came up when identifying rodents

\- Capture Level: Information on each capture, including the date, rodent ID, site ID, station, recapture and lab capture, and any flags/notes

\- Seed Level: Information on each seed found in Heteromyid cheek pouches, including the date, rodent ID, site ID, station, seed length, seed major and minor widths, seed descriptions if needed, and flags

## Disclaimer of AI Use

AI was used in this project to create spreadsheets from raw, handwritten data. ChatGPT and Claude were the primary two models used to do this. ChatGPT was used as the primary data entry, and Claude was used for double entry. The following are links to my ChatGPT conversations:

[Conversation 1](https://chatgpt.com/g/g-p-69c4577d7bd481918a42685e6db81e7a-data-rescue/c/69c45900-7da0-83e8-b68a-18dac4fe42c2){.uri}

[Conversation 2](https://chatgpt.com/g/g-p-6aa2dd25f37c8191815160bf674808ca-mccloskey/c/6aa2dd52-97c0-83e8-94c5-ef020b6ab303){.uri}

[Conversation 3](https://chatgpt.com/g/g-p-6aa2dd25f37c8191815160bf674808ca-mccloskey/c/6af5f12b-bda0-83e8-ab81-655f49cfae67){.uri}

## Weeks Covered

The following is a list of the content used by week.

\- Week 1: Line 23 of this ReadMe file

\- Week 3: Lines 24-31, 51-56, 120-123, 191-194

\- Week 4: Lines 35-41, 58-68, 94-103, 182-187, 200-210, 216-218, 261-266, 285-290, 292-297

\- Week 5: Lines 78-88, 105-116, 124-133, 224-236, 268-279

\- Week 6: Lines 70-74, 151-157

\- Weeks 8-10: The creation of this RStudio Project and the GitHub repository

\- Week 11: Lines 161-166, 170-176
