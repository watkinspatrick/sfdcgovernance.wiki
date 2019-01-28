The object for this is simple enough: **FieldPermissions**

Available in SOAP, REST, Apex, ToolingAPI

_Don't forget the caveats about the length of the **Field** and **Sobjecttype** fields [here](https://github.com/watkinspatrick/sfdcgovernance/wiki/Treating-Permissions-as-Data-for-Analysis)_

### What it's got
#### Base Permissions (with bunches of caveats)
Field level security is captured in this object.  The two basic permissions are **PermissionsRead, PermissionsEdit**.  These define whether you can see a field or whether you can edit it.  However, don't think that this is actually a TRUSTED source for this information!  Ha!  It really gives you only the bare minimum and when you start getting into standard object stuff, it's just downright weird sometimes:
1. *PermissionsRead* is a bit irrelevant.  If the profile or permission set does not have read access, there's just no record at all in the table (more efficient from a data storage standpoint).  Effectively though, this means that you will never see a false value in this field and from a data modeling and insert standpoint, you cannot ever update this field. 
2. If the Field cannot have permissions granted to it, then you will not see any record for it in this object DESPITE having access to the field.  This is controlled by a **describeSobject** attribute from [apex](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dynamic_describe_objects_understanding.htm) called **Permissionable**.  If that attribute is False, then you should NOT find an entry for it in **FieldPermissions**.  Oh, except of course there's all kinds of random exceptions (Note that your mileage may vary based on which standard objects are enabled in your org--this covers all the SCENARIOS I've ever run across though):
     1. Both the **Case** object and **SocialPersona** are completely drunk and disorderly.  Know how I said that the **Field** field on this object is a concatenation of the Object API Name + Period + Field API Name? Well, for whatever reason these following fields ONLY have the field name in the **Field** field, though they DO have the correct object name in the **Sobjecttype** field.  I handle this by maintaining a field override for how the CORRECT ObjectName.FieldName would map to how it ACTUALLY shows up in this object:

          | Real API Name               | How it shows up in FieldPermissions    |
          |-----------------------------|----------------------------------------|
          | SocialPersona.Klout         | Klout                                  |
          | SocialPersona.Userid        | Userid                                 |
          | Case.IsClosedonCreate       | ClosedonCreate                         |
          | Case.IsSelfServiceClosed    | IsSelfClosed                           |
          | Case.IsVisibleInSelfService | IsVisibleInCss                         |
     2. **Address Fields** on standard objects are of course those super weird fields that are only treated as one field, but in the background are multiple fields.  You cannot grant access directly to the COMPONENTS of an address field directly--only to the address field itself.  I guess that makes sense as there's not really a reason you would grant City but not Country for instance.  As such, to effectively GIVE access to those fields (which ARE listed as permissonable), you must map to the field they actually get their permissionability from.  I do this again by just appending to my simple mapping table:

          | Real API Name                  | How it shows up in FieldPermissions |
          |--------------------------------|-------------------------------------|
          | Account.BillingCity            | Account.BillingAddress              |
          | Account.BillingCountry         | Account.BillingAddress              |
          | Account.BillingGeocodeAccuracy | Account.BillingAddress              |
          | Account.BillingLatitude        | Account.BillingAddress              |
          | Account.BillingLongitude       | Account.BillingAddress              |
          | Account.BillingPostalCode      | Account.BillingAddress              |
          | Account.BillingState           | Account.BillingAddress              |
          | Account.BillingStreet          | Account.BillingAddress              |

          Repeat this for all of the standard fields on standard objects that end with **City, Country, GeocodeAccuracy, Latitude, Longitude, PostalCode, State and Street** fields.  That sounds easy, but there's a variety of things prefixed on those across the objects like **Billing-, Shipping-, Mailing-, Other-**
          1. Of special note because it's a source of double weirdness as we will get into next is if you have Person accounts turned on.  Then you need to also account for **PersonMailing- and PersonOther-** which show up on Account but are really driven from Contact.
     3. If you happen to be unfortunate enough to have person accounts turned on, this leads to more unexpected weirdness like pretty much everything with person accounts does.  Essentially Person Accounts "extends" shadow versions of fields from Contact onto Account.  From a FieldPermissions standpoint, this means that if you want to understand if a user has access to a certain **PERSON ACCOUNT** field on Account, then you need to look to that field on **CONTACT**.  If you think about it, makes sense because they are linked in the backend (update to one updates the other essentially), but it is a bit counter-intuitive.  For custom fields, you just take any field that ends in **__pc** and find a version of that field that exists on the Contact object with __c instead.  Again, that mapping can be done pretty easily with the same simple mapping table.  For standard fields, they are all prefixed with **Person-** on the account object and of course don't have any **__c** or **__pc** suffix.  So to illustrate all three types of Person Account mappings (because of the double-weird case of address person account fields mentioned above) you'd end up with custom, standard and standard address entries in your mapping table like so:

          | Real API Name                        | How it shows up in FieldPermissions |
          |--------------------------------------|-------------------------------------|
          | Account.PersonEmail                  | Contact.Email                       |
          | Account.Customfield__pc              | Contact.Customfield__c              |
          | Account.PersonMailingAddress         | Contact.MailingAddress              |
          | Account.PersonMailingCity            | Contact.MailingAddress              |
          | Account.PersonMailingCountry         | Contact.MailingAddress              |
          | Account.PersonMailingGeocodeAccuracy | Contact.MailingAddress              |
          | Account.PersonMailingLatitude        | Contact.MailingAddress              |
          | Account.PersonMailingLongitude       | Contact.MailingAddress              |
          | Account.PersonMailingPostalCode      | Contact.MailingAddress              |
          | Account.PersonMailingState           | Contact.MailingAddress              |
          | Account.PersonMailingStreet          | Contact.MailingAddress              |

     4. The final head-scratcher for where things don't line up is concerning standard lookup fields on standard objects.  In these cases, for whatever bizarre reason it doesn't use the API name for the field in the FieldPermissions table, but rather the API name without the **-id** part on the end.  This is also known as the **RelationshipName** in the describeSobject information.  If you took this to its logical conclusion you would think that custom lookup fields would also go by their **-__r** suffix as well, but thankfully they don't.  This is just somewhere where it's completely inconsistent between Standard and Custom objects/fields.  Once again though, it's fairly easy to create a mapping table to map these values by removing the **-id** from the actual field API name:

          | Real API Name    | How it shows up in FieldPermissions |
          |------------------|-------------------------------------|
          | Account.ParentId | Account.Parent                      |
          | Asset.AccountId  | Asset.Account                       |

3. **PermissionsEdit** cannot be set in the following circumstances, which totally make sense but which can trip you up:
     1. The Field is a formula field (Calculated is an attribute in describeSobject)
     2. The Field is an AutoNumber field (Autonumber is an attribute in the describeSobject)--you CAN'T rely on a field type remember because the standard Name field can be either text OR AutoNumber).
     3. The Field is on a **Custom Setting**.  You cannot tell the difference looking at nomenclature between custom settings and custom objects, so again, you need to profile your objects based on whether they are a custom setting or not using describeSobject.
     4. The Field is the field **Contract.EndDate**, which from my research is standard field of a type that is normally editable (it's a date field), is also permissionable, but where the system will not allow you to set it as editable.  You basically have to hard-code this exception into your logic, which kinda sucks.  I wish there were just an attribute for "IsReadOnly".
     5. The Field is **Case.IsClosedonCreate, Case.IsSelfServiceClosed, or Case.IsVisibleInSelfService**. To confuse matters EVEN MORE, those three fields from case that don't show up with their proper names in **FieldPermissions** also have the same problem as Contract.EndDate, where they look like you should be able to grant them the edit permission but actually cannot.  They are not able to be granted the edit permission even though they are flagged as **Updateable** and every other field with the same set of attributes IS able to be set at editable.  Again, you just have to hardcode these in.

#### Other useful fields
Very UNhelpfully, this object DOES NOT include your standard audit fields like createdbyid, lastmodifieddate, etc.  This would be super helpful for seeing who screwed up what and when.  Please vote on this idea I posted if you feel this would be helpful:
[Add audit fields to FieldPermissions Object](https://success.salesforce.com/ideaView?id=0873A000000lGXhQAM)

All this object does have is a systemmodstamp, so you can possibly figure out what change updated it but I have found it unreliable as sometimes an unrelated update to the profile through a deployment or something will cause updates to the mod stamp.  


