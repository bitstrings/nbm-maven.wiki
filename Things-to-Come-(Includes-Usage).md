**Releases (Stable & Unstable): [Here](https://github.com/bitstrings/nbm-maven/wiki/Releases-%28Stable-&-Unstable%29)**

### Version 3.11.1-1

#### Goal `nbm:webstart-app`

 * Add `Application-Name` manifest attribute (security); **_DONE_**
 * Add `Application-Library-Allowable-Codebase` manifest attribute (security); **_DONE_**
 * Add `Caller-Allowable-Codebase` manifest attribute (security); **_DONE_**
 * Pack200. **_DONE_**

##### Added Parameters

|Parameters|Type|Description|
|----------|----|-----------|
|applicationName|`String`|The application name which can be used as metadata. It is also used for the `Application-Name` manifest attribute value (if `autoManifestSecurityEntries` is enabled). <br/>**Default: `If not set, the jnlp information/title, otherwise branding token is used.`** <br/>**Since: `3.11.1-1`**|


###### jarsConfig/manifestEntries

|Parameters|Type|Description|
|----------|----|-----------|
|applicationName|`String`|The application name. Manifest attribute: `Application-Name`. <br/>**Since: `3.11.1-1`**|
|applicationLibraryAllowableCodebase|`String`|Identifies the locations where your signed RIA is expected to be found. Manifest attribute: `Application-Library-Allowable-Codebase`. <br/>**Since: `3.11.1-1`**|
|callerAllowableCodebase|`String`|Identify the domains from which JavaScript code can make calls to your RIA. Manifest attribute: `Caller-Allowable-Codebase`. <br/>**Since: `3.11.1-1`**|


**NOTE**

I am aware that signing an already signed jar requires a second JNLP. I am looking into this. So I recommend using `<signingRemoveExistingSignatures>true</signingRemoveExistingSignatures>` for the time being.


### Some Day

#### Goal `nbm:webstart-app`

 * Multiple signature handling;
 * Better performance.
