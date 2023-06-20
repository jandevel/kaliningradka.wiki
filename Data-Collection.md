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
  - 2 - No image links on the page
  - 3 - Page failed to load (timeout)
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
### Getting links and images
**Missed newspaper issues**<br>
The following newspaper issues are missed (No image links on the page):<br>
[Калининградская правда, 1953-06-25](https://kaliningradka.kantiana.ru/archive/newspapers/941/)<br>
[Калининградская правда, 1953-06-25](https://kaliningradka.kantiana.ru/archive/newspapers/11726/)<br>
[Калининградская правда, 1958-10-17](https://kaliningradka.kantiana.ru/archive/newspapers/2151/)<br>
[Калининградская правда, 1958-05-26](https://kaliningradka.kantiana.ru/archive/newspapers/2286/)<br>
[Калининградская правда, 1986-09-01](https://kaliningradka.kantiana.ru/archive/newspapers/10076/)<br>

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

### Images
`download_images_log.csv.gz` - the log file for downloaded images
`download_images_response_error_log.csv.gz` - the log file containing records for those images that could not be downloaded in the previous one (status=2)
`image_links.txt` - log for getting links to images

For analysis:
- remove records from `download_images_log.csv.gz` where status = 2
- concat records from `download_images_log.csv.gz` and `download_images_response_error_log.csv.gz`
- remove duplicates
- join `image_links.txt` by the `link` column

**Numerical statistics**
- 49714 links were parsed
- 1 link is corrupted (binary data)
- 7 links were downloaded manually

**Duplicates**
- 1378 parsed links are duplicated. It means that different HTML pages refer to the same links.
- Maximum number of duplicates for a page is 3
- After removing duplicates, 48314 image files remain

! Provide example

**Insights**
- There are 12171 newspaper issues (unique dates)