The object for this is simple enough: **FieldPermissions**

Available in SOAP, REST, Apex, ToolingAPI

_Don't forget the caveats about the length of the **Field** field [here](https://github.com/watkinspatrick/sfdcgovernance/wiki/Treating-Permissions-as-Data-for-Analysis)_

### What it's got
#### Base Permissions (with bunches of caveats)
Field level security is captured in this object.  The two basic permissions are **PermissionsRead, PermissionsEdit**.  These define whether you can see a field or whether you can edit it.  However, don't think that this is actually a TRUSTED source for this information!  Ha!  It really gives you only the bare minimum and when you start getting into standard object stuff, it's just downright weird sometimes:
1. *PermissionsRead* is a bit irrelevant.  If the profile or permission set does not have read access, there's just no record at all in the table (more efficient from a data storage standpoint).  Effectively though, this means that you will never see a false value in this field and from a data modeling and insert standpoint, you cannot ever update this field. 
2. 

#### Other useful fields
Very UNhelpfully, this object DOES NOT include your standard audit fields like createdbyid, lastmodifieddate, etc.  This would be super helpful for seeing who screwed up what and when.  Please vote on this idea I posted if you feel this would be helpful:
[Add audit fields to FieldPermissions Object](https://success.salesforce.com/ideaView?id=0873A000000lGXhQAM)

All this object does have is a systemmodstamp, so you can possibly figure out what change updated it but I have found it unreliable as sometimes an update to the profile through a deployment or something will cause updates to the mod stamp.  


