# Ideas

## Demonstrate event to mail flow using a script

* An event happens
* Event handler receives event {"type":"thing-changed", "uri": xyz"}
* Event handler writes a glue script to perform the following operations
* Get 'subscriber emails' for entity referred to by uri
  * GET http://subscriber-service/?entity=uri
* Get data from uri of event
  * GET uri
* Render entity data
  * POST render-service/template-for-event -d $data
* Convert rendered HTML to email HTML
  * POST inline-styles-service -d $html
* Generate mail for each subscriber email address
  * POST http://mail-gen-service -d $html $address $from
* Spool each mail
  * POST http://mail-service -d mail-body