All scanned copies of newspaper issues are stored at the following link:<br>
[БФУ им. Канта](http://kaliningradka.kantiana.ru/)

Uploading images involves two steps:
- Getting links to images
- Loading images

## Getting links to images
- It is necessary to parse all pages `https://kaliningradka.kantiana.ru/archive/newspapers/{NUMBER}/` where NUMBER varies from 1 to 12600 (2023-06-15)
- All found links to images must be saved in a text file

## Loading images
Iterate over the links in the text file and save images

All links have the next format:<br>
`https://kaliningradka.kantiana.ru/media/preview/%D0%9A%D0%9F/{YEAR}/{NUMBER}-{DAY}-{MONTH}-{YEAR}/{NUMBER}-{MONTH}-{YEAR}-{PAGE}.jpg`