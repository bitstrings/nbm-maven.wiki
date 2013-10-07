### Version 3.11.1

 * New <jarsConfigs> - Brings per Jar configuration;
 * Permissions and Codebase manifest attributes part of <jarsConfig>;
 * Signing got a little faster (less IO);
 * More compact signing output.

## Goal `nbm:webstart-app`

### New Parameters

|Parameters|Type|Description|
|----------|----|-----------|
|jarsConfigs|`List<JarsConfig>`|Specific configuration for Jars.  <br/>**Since: `3.11.1`**|
|excludeStartupJarFromConfig|`boolean`|Exclude the `statup.jar` from being included in JarsConfig. <br/>**Default: `false`** <br/>**Since: `3.11.1`**|

### Jars Configuratons <jarsConfigs>

Structure:

```xml
<jarsConfigs>
    <jarsConfig>
        <manifestEntries>
            <permissions/> <!-- sandbox or all-permissions -->
            <codebase/> <!-- used to restrict the code base of the JAR to specific domains. You may use *. -->
            <trustedOnly/> <!-- true or false -->
            <trustedLibrary/> <!-- true or false -->
        </manifestEntries>
        <jarSet>
            <includes>
                <include/> <!-- ant style pattern -->
                ...
            </includes>
            <excludes>
                <exclude/> <!-- ant style pattern -->
                ...
            </excludes>
        </jarSet>
    </jarsConfig>
</jarsConfigs>
```

#### manifestEntries

|Parameters|Type|Description|
|----------|----|-----------|
|permissions|`String`|Used to verify that the permissions level requested by the RIA when it runs matches the permissions level that was set when the JAR file was created.<br/>**See: http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/no_redeploy.html#permissions**<br/>**Since: `3.11.1`**|
|codebase|`String`|used to restrict the code base of the JAR to specific domains.<br/>**See: http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/no_redeploy.html#permissions**<br/>**Since: `3.11.1`**|


### Some Day

 * Better performance through more parallelization;
 * Multiple signature handling.
