# Treating Permissions as Data for Analysis
In the course, we discuss using other skillset other than your traditional Salesforce Developer or Administrator to streamline, untangle and analyze permissions in Salesforce.com.  This is a guide on how to do that and model the different permissions types along with all of the gotchas of getting this information out of the various APIs it hides in throughout the system.  

The real power comes from getting all of these permissions in their raw form out into a relational database and being able to use traditional SQL to analyze them.  SOQL has too many limitations to do this and as you will see, the information needed really comes from a variety of APIs, meaning using SOQL alone would basically be impossible.  Note that this guide may not be comprehensive as permissions that are even available change from org to org based on features that have been purchased or turned on by support.

## General Knowledge and Approach
### Permissions Data Model
Familiarize yourself with the permissions data model first.  Everything really revolves around the **PermissionSet** object.  Every profile has an underlying permission set driving it.  It is just not accessible through the permission set interface in the system.

[Crow's Foot Data Model](https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_erd_profile_permissions.htm)

### BIGGEST GOTCHA: The Dreaded SobjectType and TableEnumorId fields
Salesforce apparently never planned their schema for the idea of namespaces or the fact that people might actually use all of the 40 characters given to them in naming an object.  The **sobjecttype** or **TableEnumorId** fields on ANY standard object is only set to 40 characters.  However, an object name can be much longer if it has a namespaceprefix. Even without a namespaceprefix, you can create an object that is 40 characters and then the __c is added to the end, making it 43. The max length of a namespaceprefix is 15, then the double underscore, then the object name, so 15 + 2 + 43. The length of this field on all of these objects should be 60, not 40.  Here are the objects I've found affected by this bug so far:
* MatchingRule
* SlaProcess
* AssignmentRule
* RecordType
* FieldPermissions
* ObjectPermissions
* DuplicateRule
* QueueSobject

Also impacted is the field named **Field** on the **FieldPermissions** object, which is even worse because it is set to 40 characters but actually contains the Object name AND the Field name and a period in between, which would mean that it REALLY should be object namespace (15) + double underscore (2) + Object Name (43) + Period (1) + Field Namespace (15) + Double Underscore (2) + Field Name (43) = 121.  Yeah, that one's WAY off.

This is due to the fact that SF is a metadata-driven system.  Under the covers, the database if capable of holding larger amounts of data than what is defined at the metadata level.  Admins who have ever made a field SHORTER in length know this as your existing values that are longer than the new length don't get truncated--instead they just cause headaches if you ever try to edit those records.  You will really start to notice this issue when doing analysis if you have a bunch of managed packages in your org. How did Salesforce respond when I reported this obvious bug to them years ago?

[Unhelpful help article explaining that when we say "Length" we didn't actually mean for you to take that SERIOUSLY!](https://help.salesforce.com/articleView?id=000270252&language=en_US&type=1)

As an interesting side note, Salesforce does track this internally in their GUS system as bug W-2511665.  They just don't externally acknowledge it via a known issue because it's "how it was designed" and apparently designs can't be wrong.  To their credit, the folks I've talked to about it are working on it but have no timeline for when it will be fixed.  It's apparently a pretty fundamental change that would be hard to implement.

So, when you are replicating this data to a relational database, of course every standard ETL tool actually trusts what the schema says and sets up the target fields in your target database to be the incorrect length.  Tools like [DBAmp](http://www.forceamp.com/) do have mechanisms for this that will allow you to override the field length, so look for those options.  Worst case, some apex to put this information into a custom object where you control the lengths may be required.  Note that Salesforce for most API calls WILL give you the entire underlying value, despite what the metadata says the length is.  The exception to this is the **getUpdated()** call in the SOAP API, which truncates it as well.  

I personally like DBAMP as a solution for getting data out of SF as it has a feature called "Metadata Override" that allows you to fix this when replicating data out:
http://forceamp.com/hats/DBAmpDoc.pdf

### Watch out for Duplicates!
Though this REALLY shouldn't be possible, you need to be very careful when inserting or upserting into these objects.  I have run into this on the **FieldPermissions** object where you can actually create TWO entries for the same permission set (or permission set driving a profile, which is effectively for that profile) for the same field in that object.  The behavior I've observed is that effectively it just takes the most recently created one as the truth.  Making any updates to any of these will throw a duplicate id error, but oddly that does NOT occur when actually generating the duplicates.  

# Coming Soon
* SetupEntityAccess
* PageLayoutAssignment
* DefaultRecordtype
* Recordtype
* TabPermission-Hidden
* TabPermission-DefaultOn
* TabPermission-DefaultOff
* ApexPage
* ApexClass
* CustomPermission
* ServicePresenceStatus
* ConnectedApplication
* TabSet
