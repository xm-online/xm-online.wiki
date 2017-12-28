# idOrKey explanation

`idOrKey` - is a field to identify an XM Entity (Domain Object) by id or key.
* `id` - is a technical XM Entity identifier and represents as a sequence number. Fully unique in tenant workspace.
* `key` - is a logical XM Entity identifier and represents based on rules for XM Entity type.

## Examples
1.  Account Domain Object in Telecommunication area will contain `id` as a sequence number and `key` will be as MSISDN (Mobile Subscriber ISDN Number). 
At the same time, MSISDN could be reissued. So, we will have several XM Entities with same `key` but with different `id` and only one will be marked as not removed.
2. Car Domain Object will contain `id` as a sequence number and `key` will be as VIN (Vehicle Identification Number). This gives us the opportunity not to remember the technical identifier and easy find the Car by its VIN.