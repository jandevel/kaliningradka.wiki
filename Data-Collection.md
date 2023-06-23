All scanned copies of newspaper issues are stored at the following link:<br>
[БФУ им. Канта](http://kaliningradka.kantiana.ru/)

Uploading images involves two steps:
- Getting links to images
- Loading images

## Getting links to images
- It is necessary to parse all pages `https://kaliningradka.kantiana.ru/archive/newspapers/{NUMBER}/` where NUMBER varies from 1 to 12600 (2023-06-15)
- All found links to images must be saved in a text file

Output text file (log) `image_links.txt` is in CSV format and has the following fields:
- HTML page number (1-12610)
- Status
  - 1 - Success
  - 2 - No image links on the page (page does not exist)
  - 3 - Page failed to load (timeout or missed issues)
- Page URL
- Image link ("failed" if status 2 or 3)

## Loading images
Iterate over the links in the text file and save images

All links have the next format:<br>
`https://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/{YEAR}/{NUMBER}-{DAY}-{MONTH}-{YEAR}/{NUMBER}-{MONTH}-{YEAR}-{PAGE}.jpg`

Output text file (log) `download_log.csv` is in CSV format and has the following fields:
- Line number in `image_links.txt` (not HTML page number)
- Date of newspaper issue
- Number of newspaper issue
- Page number
- Status
  - 1 - Success
  - 2 - Failed to download (response code 502, 504) 
  - 3 - Image URL does not match expected format
- Link to image
- Downloaded file name in format `{YYYY}_{MM}_{DD}_{NNN}_{PP}.{EXT}`, where:
  - YYYY - year from 1946 to 1991
  - MM - month from 01 to 12
  - DD - day from 01 to 31
  - NNN - issue number, three digits number from 001 to 399
  - PP - page number, two digits number from 01 to ...
  - EXT - Image file extension, string and has two possible options (jpg, png)
- Image file extension

## EDA
### Getting links to images
**Corrupted image**
https://kaliningradka.kantiana.ru/archive/newspapers/505/ contains corrupted image link (data:image/png;base64,iVB...). 
Remove it from log.

**Missed newspaper issues  (status=3)**<br>
The following newspaper issues are missed (No image links on the page):<br>
https://kaliningradka.kantiana.ru/archive/newspapers/941/ - Калининградская правда, 1953-06-25 <br>
https://kaliningradka.kantiana.ru/archive/newspapers/11726/ - Калининградская правда, 1953-06-25 <br>
https://kaliningradka.kantiana.ru/archive/newspapers/2151/ - Калининградская правда, 1958-10-17 <br>
https://kaliningradka.kantiana.ru/archive/newspapers/2286/ - Калининградская правда, 1958-05-26 <br>
https://kaliningradka.kantiana.ru/archive/newspapers/10076/ - Калининградская правда, 1986-09-01 <br>

**HTML page does not exist (status=2)**<br>
There are 21 such HTML pages:<br>
https://kaliningradka.kantiana.ru/archive/newspapers/1/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/2/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/3/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/1276/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/1277/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/2854/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/4479/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/4494/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/5020/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/5180/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/6108/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12600/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12601/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12602/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12603/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12604/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12605/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12606/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12607/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12608/ <br>
https://kaliningradka.kantiana.ru/archive/newspapers/12609/ <br>

### Loading images
**Detected issues in links**
- The filename extension can be in lowercase or uppercase (jpg, JPG)
- Images have different extensions (jpg, png)
- Underscore, two dashes, the symbol "%20" can be used as a delimiter instead of a dash
- Two dots before file extension
- One link is corrupted
- Seven links have unpredictable URLs and was downloaded manually

Examples:<br>
`http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1955/129-1-7-55/129-7-55_1.jpg` <br>
`http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1991/99-21-5-91/99-%205%20-%2091-4.jpg` <br>
`http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1951/182-15-9-51/182-9-51-4..png`

**Corrupted links (HTML line numbers)**<br>
1878 - no link (binary content)

**Manually downloaded (Image URL does not match expected format)**<br>
Seven links have unpredictable URLs and was downloaded manually:<br>
http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1965/102-1-5-65/4.jpg <br>
http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1965/108-9-5-65/108-5-6504.jpg <br>
http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1986/169-24-7-86/169-7-86.jpg <br>
http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1972/289-12-12-72(2)/289-12-72-1.jpg <br>
http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1972/289-12-12-72(2)/289-12-72-2.jpg <br>
http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1972/289-12-12-72(2)/289-12-72-3.jpg <br>
http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1972/289-12-12-72(2)/289-12-72-4.jpg <br>

## Analysis
File descriptions: <br>
`download_images_log.csv.gz` - the log file for downloaded images <br> 
`download_images_response_error_log.csv.gz` - the log file containing records for those images that could not be downloaded in the previous one (status=2)<br>
`image_links.txt` - log for getting links to images

[Notebook - EDA]()

### Data preparation
- 49714 links were parsed
- 1 link is corrupted (binary data)
- 7 links were downloaded manually

Total records (image links): 49714 <br>

- remove records from `download_images_log.csv.gz` where status = 2
- concat records from `download_images_log.csv.gz` and `download_images_response_error_log.csv.gz`
- remove corrupted link (index = 1877)
- remove duplicates using `image_link` column
- [optional] join `image_links.txt` by the `link` column

Total records (image links): 49713 <br>
Number of unique image links: 48331

### Data Quality Check
Check the notebook for details
- Fix manually downloaded images (3 records)
- Remove rescanned duplicates from the table
- Remove filename duplicates from the table and manually download 2 images
- Fix 80 files having incorrect extensions
- Fix 4 files having incorrect month
- Fix 17 file having incorrect file format
- Remove 4 files from folder (duplicates)

Total records (image links): 48308 <br>
Number of unique image links: 48308 <br>
Number of unique images: 48308 <br>
Number of files in the "raw_data" folder: 48308 <br>


## Summary
- There are 48 308 pages
- There are 12 215 issues
- There are 2073 images having PNG format
- Many images do not match the file names (need to validate at the Object Detection stage)
- There are a lot of issues missing in some years (e.g. 1953, 1962, 1982). Check the plot for details.
- At least 631 issues are missed in the data
- At least 458 missed pages in the issues
- There are 81 issues having more than 4 pages
- Some issues are corrupted (e.g. white page - 1955-01-07_004_04.jpg)

[[images/eda/eda_extension_dist.png]]
![eda_extension_dist.png](images%2Feda_extension_dist.png)

![eda_issues_years_dist.png](images%2Feda_issues_years_dist.png)

![eda_issues_month_dist.png](images%2Feda_issues_month_dist.png)