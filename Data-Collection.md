All scanned copies of newspaper issues are stored at the following link:<br>
[БФУ им. Канта](http://kaliningradka.kantiana.ru/)

Uploading images involves two steps:
- Getting links to images
- Loading images

## Getting links to images
- It is necessary to parse all pages `https://kaliningradka.kantiana.ru/archive/newspapers/{NUMBER}/` where NUMBER varies from 1 to 12600 (2023-06-15)
- All found links to images must be saved in a text file

The following newspaper issues are missed:<br>
[Калининградская правда, 1953-06-25](https://kaliningradka.kantiana.ru/archive/newspapers/941/)<br>
[Калининградская правда, 1953-06-25](https://kaliningradka.kantiana.ru/archive/newspapers/11726/)<br>
[Калининградская правда, 1958-10-17](https://kaliningradka.kantiana.ru/archive/newspapers/2151/)<br>
[Калининградская правда, 1958-05-26](https://kaliningradka.kantiana.ru/archive/newspapers/2286/)<br>
[Калининградская правда, 1986-09-01](https://kaliningradka.kantiana.ru/archive/newspapers/10076/)<br>

## Loading images
Iterate over the links in the text file and save images

All links have the next format:<br>
`https://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/{YEAR}/{NUMBER}-{DAY}-{MONTH}-{YEAR}/{NUMBER}-{MONTH}-{YEAR}-{PAGE}.jpg`

### Issues
- The filename extension can be in lowercase or uppercase (jpg, JPG)
- Images have different extensions (jpg, png)
- Underscore, two dashes, the symbol "%20" can be used as a delimiter instead of a dash
- Two dots before file extension
- One link is corrupted
- The following links have to be downloaded manually:

Examples:<br>
`http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1955/129-1-7-55/129-7-55_1.jpg` <br>
`http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1991/99-21-5-91/99-%205%20-%2091-4.jpg` <br>
`http://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/1951/182-15-9-51/182-9-51-4..png`

### Corrupted links (line numbers)
1878 - no link (binary content)