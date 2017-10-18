The collections.txt in a test plan tells which actor/profile/option to target. In the Conformance tool, tests are loaded from collections.txt which follow a specific naming convention. There are three parts to this convention. Actor, profile, and option. Actor is always required but the profile and option are optional. If they are excluded, profile will default to XDS, and option will default to Required. 

The simplest collection is `actor`.  It means that a default profile (XDS) and option (Required) will be applied. 

If a test plan targets a specific profile, such as the XCA-I, it can be appended with an underscore to the actor like so: (Omitting the option defaults to the Required option.)

`actor_xca-i`.

If a test plan targets a specific option, such as the XUA, it can be appended with an underscore to the actor like so:

`actor_xua`.

When both the profile and option need to be specified, use all three parts. For example:

`actor_profile_option`.

Actor code is keyed off the ActorType#shortName and ConfTestsTabs.xml actor tab tcCode (test collection code) attribute.
Profile is keyed of the ConfTestsTabs.xml profile tab tcCode attribute. This is free text for now.
Option is keyed off the ConfTestsTabs.xml option tab tcCode attribute. This is free text for now.

Tabs:
Conformance test tool uses a three-tier menu system, with the Actor being the top-level, followed by Profile, and then Option.
Each tab is represented by a Tab element.
The top level tab must be an Actor. Next, the Profiles tab element is defined. There can be more than one profile tab. Finally the Option tab is nested under the Profile. There can be more than one option.

This user defined configuration is maintained in   
${project_home}\xdstools2\src\main\webapp\toolkitx\tool-tab-configs\ConfTestsTabs.xml.
Tab example:
```
<tab label="Repository" type="actor" tcCode="rep" displayColorCode="#D0E4F6">
   <tabs label="Profiles">
      <tab label="XDS" type="profile" tcCode="xds">
         <tabs label="Options">
            <tab label="Required"  type="option" tcCode="" externalStart="false"/>
            <tab label="XUA Option" type="option" tcCode="xua" externalStart="false"/> 
         </tabs>
      </tab>
   </tabs>
</tab>
```
In the above example, there is an actor tab with the label “Repository”, with the profile being “XDS” and two options: Required and XUA Option. The system uses the tcCode hierarchy to locate the matching test collections. 

Test:

Xdstools2 module has a unit test ToolTabConfigVerifyTcCodesTest#'Verify if Tc codes in ToolTabConfig match values in ActorType' which can be run to verify if all codes are valid in the ConfTestsTabs.xml file.

Sample output of the unit test is shown below.

```
Checking actor Registry... 8 xds option(s) verified using ActorType enum.
Checking actor Repository... 2 xds option(s) verified using ActorType enum.
Checking actor Document Recipient... 2 xds option(s) verified using ActorType enum.
1 mhd option(s) verified using ActorType enum.
Checking actor Initiating Gateway... 3 xds option(s) verified using ActorType enum.
Checking actor Responding Gateway... 3 xds option(s) verified using ActorType enum.
Checking actor Imaging Document Consumer... 1 xds-i option(s) verified using ActorType enum.
Checking actor Imaging Document Source... 1 xds-i option(s) verified using ActorType enum.
Checking actor Initiating Imaging Gateway... 1 xca-i option(s) verified using ActorType enum.
Checking actor Responding Imaging Gateway... 1 xca-i option(s) verified using ActorType enum.

Process finished with exit code 0
```

Known issues:
There is a bug with `actor_profile` where profile is not XDS.

New changes coming soon:

Test collection naming conventions change from `actor_profile_option` to `actor(profile)_option`.
Note: There was a 1:1 relationship between test collection actor and the ActorType. This 1:1 relationship was introduced by BuildCollections#findActorType(collectionName). This was Ok when there was one type of simulator per actor. With the introduction of multiple profiles for the same actor, the 1:1 relationship broke due to possibility of using separate simulators for another profile/option. To fix the problem, we used the tabConfig entirely to map test collections to actor tab in the conformance tool. The actor type has a new actorCode field, which is the test collection code, in case it is needed. If the actorCode is null, the Getter method returns the shortName, else it returns the actorCode.

Fix `actor_profile` bug where profile is not XDS.

