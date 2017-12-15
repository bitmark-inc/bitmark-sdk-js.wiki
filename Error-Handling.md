This page is intended to help you better deal with errors when using Bitmark SDK. When you encounter an error in your application when using Bitmark SDK, please use `err.code` to see which error occurs and find the corresponding explanation below and try the suggested solution.

If you get some unexpected errors which are not mentioned in the list or the solution does not work, please contact Bitmark developers for help. In addition to providing error messages, the `asset_id` or `bitmark_id` will be very helpful for us to locate the problem.

***


**1000 Invalid Parameter**
> Refer to the SDK document and check if all parameters are correctly set.

**2001 Authentication Failed**
> Refer to the API document and check if the request is correctly signed.

**2002 Asset Already Registered**
> Once an asset is registered in the blockchain, its name, metadata and accessibility can’t be changed. Remove the asset description (name and metadata) and adopt the same accessibility and then retry.

**2003 Asset File Not Provided**
> Call loadFileFromPath to provide the asset file and retry issue.

**2004 Previous Transaction Not Confirmed Yet**
> You’re trying to transfer an unconfirmed bitmark. Please wait until it is confirmed and then retry. To know the detail of a bitmark, use `API.getBitmark`.

**2005 Bitmark Already Transferred**
> Try to transfer another valid bitmark if there is one.

**2006 Asset Not Confirmed Yet**
> You’re trying to download an unconfirmed asset. Please wait until it is confirmed and then retry. To know the detail of an asset, use `API.getAsset`.  

**2007 Asset File Access Denied**
> This is a private asset with limited access. Only issuers and the current bitmark owner have the access right. Make sure the requester owns a valid bitmark.

**4000 resource not found**
> Make sure the requested resource exists.

**7000 Service Failed**
> Retry and contact Bitmark developers if the error keeps recurring.