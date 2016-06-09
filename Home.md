Welcome to the WebSiapBro wiki!

Lets start with views
to pass variable in template html
for example we need to show list item in html
## Create Dashboard.php in folder Functions/
`<?php`

`require 'Moduls/Views.php';`

`/**`
`* `
`*/`
`class Dashboard extends Views{`
	
	`function __construct(){`
		`parent::__construct();`
	`}`
	
	`public function home(){`
		`$data = array(`
				`'key'=>array('list_item','wew')`
				`,'val'=>array(array('1','2','3'),'haha')`
			`);`
		`$this->header_view();`
		`$this->content_view('beranda.php',$data);`
		`$this->footer_view();`
	`}`

`}`

## Create beranda.php in folder Templates/

```<h1>Hello world</h1>```
```<ul>```
	```<?php if (isset($list_item) && is_array($list_item)) {```
		```foreach ($list_item as $key => $value) { ?>```
			```<li><?php echo $value;?></li>```
		```<?php }```
	```}?>```
```</ul>```


## edit in index.php

`<?php`
`require 'Depedencies/index.php';`
`$Dash = new Dashboard(); `
`$Dash->home();`
`?>`


## lastly check your browser http://localhost/websiapbro _(default)_ 

