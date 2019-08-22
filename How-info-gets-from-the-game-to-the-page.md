# How the info gets from the game to the page

This is for TT Block list v0.1.4 (22/08/2019) and will probably change.

## 1. A mod by WhitePaw extracts and exports the data to a file (JSON format).
Example JSON (outdated - pre block dump mod update)
```json
	"game_version": "1.3.1.1",
	"data": [
		{
			"block": "GSO One Block",
			"resource_name": "GSO_Block_111",
			"description": "Regular GSO block for constructing the basic structure of a Tech.",
			"id": 3,
			"enum_id": "GSOBlock_111",
			"mass": 1,
			"corp": "GSO",
			"category": "Standard",
			"grade": 0,
			"price": 126,
			"health": 250,
			...
		},
```
- Each (block) object element in the `data` array becomes a row in the table (more info below)

## 2. JSON file contents is uploaded to [http://myjson.com/](http://myjson.com/) to circumvent cross-domain issues
- The site gives you a url e.g `https://api.myjson.com/bins/1231z1` which you can use to access the JSON data via [Ajax](https://en.wikipedia.org/wiki/Ajax_(programming)) in the web page
- The reason it's accessed this way is when you open the `block-list.html` file from your hard drive (url:`file://c:\yada-yada\block-list.html`) you get a cross-domain security error when trying to load the data using relative links, perhaps because part of the content (CSS and scripts) is loaded via `http/https://` and part is loaded by `file://`. Sticking it in myjson.com and using Ajax to reference it works in all cases.
- I intend to look into making it access the data files directly using relative links instead and perhaps setting up a portable browser with the security limit lifted for development testing etc.
- No JSON has been uploaded since the block dumper mod update - no unreleased blocks made public

## 3. The [DataTables](https://datatables.net/) table loads and displays the data on page load using javascript, [jQuery](https://jquery.com/)

```javascript
		$(document).ready(function () {

			var table = $('#blocks-table').DataTable({

				// The JSON data to display
				ajax: "https://api.myjson.com/bins/1231z1",
```
- The columns (data, format etc) is setup by setting the `columns` DataTable array property :
```javascript
columns: [
    {
        "className": 'details-control',
        "orderable": false,
        "data": null,
        "defaultContent": '',
        "render": function () {
            return '<i class="fa fa-plus-square" aria-hidden="true"></i>';
        },
        width: "15px"
    },
    { "data": "block" },
    { "data": "category" },
    { "data": "corp" },
    { "data": "grade" },
    {
        "data": "price",
        "render": function (data, type, row, meta) {
            return type === 'display' ?
                data.toLocaleString() + ' ฿฿' :
                data;
        }
    },
    {
        "data": "health",
        "render": function (data, type, row, meta) {
            return type === 'display' ?
                data.toLocaleString() :
                data;
        }
    },
    {
        "data": "mass",
        "render": function (data, type, row, meta) {
            return type === 'display' ?
                data.toLocaleString() :
                data;
        }
    },
    {
        "data": "description",
        "render": function (data, type, row, meta) {
            return type === 'display' && data.length > 12 ?
                '<span title="' + data + '">' + data.substr(0, 10) + '...</span>' :
                data;
        }
    }
]
``` 
- Specific block properties from the json file are associated with columns like so `{ "data": "grade" },` or `{ "data": "FireData.Damage" },`
- The columns here match html table columns by order and referencing the html table element by id `#blocks-table` (html is decorated / modified by [DataTables](https://datatables.net/) script).




