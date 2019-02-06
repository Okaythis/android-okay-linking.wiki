# Precondition
Okay application must be installed on the device and enrolled.

# Linking
To link service throw Okay first of all you need receive **linking code** from tenant-server. [Example](https://github.com/Okaythis/okay-example)

When you have linking code you should call startActivityForResult with **action** = "_com.protectoria.okaythis.action.TENANT_LINK_" and two extras:

```kotlin
EXTRA_LINKING_CODE = "linking_code"
EXTRA_TANANT_NAME = "tenant_name"
REQUEST_CODE_FOR_LINKING = 1001
```
Example:

```kotlin
val sendIntent = Intent().apply {
            action = "com.protectoria.okaythis.action.TENANT_LINK"
            putExtra(EXTRA_LINKING_CODE, linkingCode)
            putExtra(EXTRA_TANANT_NAME, "Your app or service name")
            type = "text/plain"
        }
        startActivityForResult(sendIntent, REQUEST_CODE_FOR_LINKING)
```