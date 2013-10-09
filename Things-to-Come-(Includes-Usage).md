**Releases (Stable & Unstable): [Here](https://github.com/bitstrings/nbm-maven/wiki/Releases-%28Stable-&-Unstable%29)**

### Version 3.11.1

 * New `<jarsConfigs>` - Brings per Jar configuration;
 * Permissions and Codebase (and others) manifest attributes part of `<jarsConfig>`;
 * Signing got a little faster (less IO);
 * More compact signing output.

**NOTE**

I am aware that signing an already signed jar requires a second JNLP. I am looking into this. So I recommend using `<signingRemoveExistingSignatures>true</signingRemoveExistingSignatures>` for the time being.

### Goal `nbm:webstart-app`

#### New Parameters

|Parameters|Type|Description|
|----------|----|-----------|
|jarsConfigs|`List<JarsConfig>`|Specific configuration for Jars.  <br/>**Since: `3.11.1`**|


#### Jars Configuratons <jarsConfigs>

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
        <removeExistingSignatures/> <!-- true or false -->
        <jarSet> <!-- not using any set will apply to all jars -->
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
##### jarsConfig/jarSet

Standard Maven *includes/excludes* syntax. If no `<jarSet>` is defined then all jars all selected.

The source base directory is the NetBeans application directory.

##### jarsConfig/manifestEntries

|Parameters|Type|Description|
|----------|----|-----------|
|permissions|`String`|Used to verify that the permissions level requested by the RIA when it runs matches the permissions level that was set when the JAR file was created.<br/>**Values: `sandbox`,`all-permissions`**<br/>**See: http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/no_redeploy.html**<br/>**Since: `3.11.1`**|
|codebase|`String`|Used to restrict the code base of the JAR to specific domains.<br/>**See: http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/no_redeploy.html**<br/>**Since: `3.11.1`**|
|trustedOnly|`boolean`|Used to restrict the code base of the JAR to specific domains.<br/>**See: http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/mixed_code.html**<br/>**Since: `3.11.1`**|
|trustedLibrary|`boolean`|Used to restrict the code base of the JAR to specific domains.<br/>**See: http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/mixed_code.html**<br/>**Since: `3.11.1`**|
|extraAttributes|`Map`|Extra manifest main attributes.<br/>**Since: `3.11.1`**|

##### jarsConfig/manifestEntries/extraAttributes

Structure:

```xml
<extraAttributes>
    <name1>value1</name1> <!-- attribute name/value -->
    <name2>value2</name2> <!-- attribute name/value -->
    ...
</extraAttributes>
```

##### Usage

```xml
<plugin>
    <groupId>org.bitstrings.maven.plugins</groupId>
    <artifactId>nbm-maven-plugin</artifactId>
    <extensions>true</extensions>
    <executions>
        <execution>
            <goals>
                <goal>webstart-app</goal>
            </goals>
            <configuration>
                <masterJnlpFile>src/main/webstart/${brandingToken}.jnlp</masterJnlpFile>
                <masterJnlpFileName>${brandingToken}</masterJnlpFileName>
                <generateJnlpApplicationTemplate>true</generateJnlpApplicationTemplate>
                <additionalArguments>-J-Xms384m -J-Xmx800m -J-XX:MaxPermSize=256m</additionalArguments>
                <keystore>${jarsigner.keystore}</keystore>
                <keystorealias>${jarsigner.alias}</keystorealias>
                <keystorepassword>${jarsigner.storepass}</keystorepassword>
                <keystoretype>${jarsigner.storetype}</keystoretype>
                <signingRemoveExistingSignatures>true</signingRemoveExistingSignatures>
                <signingThreads>-1</signingThreads>
                <webappResources>
                    <webappResource>
                        <directory>src/main/resources</directory>
                    </webappResource>
                </webappResources>
                <jarsConfigs>
                    <jarsConfig> <!-- no jarSet so all jars will contain these attributes -->
                        <manifestEntries>
                            <permissions>all-permissions</permissions>
                            <codebase>*</codebase>
                        </manifestEntries>
                    </jarsConfig>
                </jarsConfigs>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Some Day

#### Goal `nbm:webstart-app`

 * Pack200;
 * Multiple signature handling;
 * Better performance.
