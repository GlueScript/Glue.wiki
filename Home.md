# Ideas

## Demonstrate 'event to mail' flow using a script

* An event happens
* Event handler receives event {"type":"thing-changed", "uri": "http://things/xyz"}
* Event handler writes a glue script to perform the following operations
* Get 'subscriber emails' for entity referred to by uri
  * GET http://subscriber-service/?entity=uri
* Get data from uri of event
  * GET http://things/xyz
* Render entity data
  * POST http://render-service/template-for-event -d $data
* Convert rendered HTML to "email friendly HTML"
  * POST http://inline-styles-service/ -d $html
* Generate mail _for each subscriber email address_
  * POST http://mail-gen-service/ -d $html $address $from
* Spool each mail
  * POST http://mail-service/spool -d mail-body