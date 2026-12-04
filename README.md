# Maastricht University Library

This is a fork of the Dataverse dashboard created by Maastricht University Library, adapted to show the data for Utrecht University.\
\
To view the dashboard:\
https://utrechtuniversity.github.io/DataverseNL_Dashboard/

All credits go to Maastricht University Library, if you also want an awesome dashboard, please follow their instructions here:\
https://github.com/MaastrichtU-Library/DataverseNL_Dashboard

## DataverseNL reporting

Monthly reports on an institution's research data in [DataverseNL](https://dataverse.nl), in English
and Dutch. 

Two reports, each in English and Dutch:

- **Executive report**, for management: headline figures, trends in charts, the faculties compared,
  and access and openness (open and restricted files, licences, access requests and time to a decision).
- **Admin report**, for curators and data stewards: waiting access requests (longest first), unpublished
  drafts, published datasets with unpublished changes (and what changed), datasets without a licence,
  datasets the token cannot check, all detailed tables and the full method.

## How the figures are made

- **Published datasets** come from the DataverseNL Metrics API, counted by first publication date,
  under the collection each dataset is in **today**. Moving a dataset moves its history; withdrawn
  datasets are not counted.
- **Year-on-year changes** in the executive report compare the same complete months of both years.
- **Storage used** is DataverseNL's own storage-size figure (`/api/dataverses/{alias}/storagesize`, needs
  the token): files in published and unpublished datasets, each counted once, the same figure as DANS's
  storage exports. Units are decimal (1 GB = 1,000,000,000 bytes). The Metrics API's "files by type" is
  not used: it counts a file once for every published version it is in.
- **Views and citations** are not available for these datasets on DataverseNL.

## Dataset downloads

DataverseNL records a download for every **file**: downloading a dataset with 100 files counts as 100.
The reports therefore estimate **dataset downloads**: for each dataset and year, the download count of
its **most-downloaded file**. Downloading all 100 files once counts as 1; 500 people downloading one
file counts as 500.

- It is an **estimate on the low side**: different people downloading different single files of the
  same dataset in the same year count as one.
- **Automated traffic is still included**; it is only reduced where a program downloads many files of
  one dataset.
- **Repeat downloads count**: anonymous downloaders cannot be told apart.
- Downloads of files **no longer in a dataset** cannot always be linked; the admin report states the share.
- The original file-download counts are kept in `downloads_by_subcollection.csv`.

## Licence

MIT, see [LICENSE](LICENSE). Maintained by Maastricht University Library.
