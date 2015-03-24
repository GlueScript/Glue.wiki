# Ideas

## Demonstrate event to mail flow using a script

* Event happens
* Event subscriber receives event {"type":"thing-changed", "uri": xyz"}
* Get 'subscriber emails' for entity referred to by uri
* * GET http://subscriber-service/?entity=uri
* Get data from uri of event
* * GET uri
* Render entity data
** POST render-service/template-for-event -d $data
* Convert rendered HTML to email HTML
** POST inline-styles-service -d $html
* Generate mail for each subscriber email address