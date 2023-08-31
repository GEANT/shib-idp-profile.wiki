# Minimal Configuration
At the bare minimum the plugin shows (Personal Data - page)[Configuration#personal-data-attributes] for the user. For this you need to define the profile configuration for user to access the page.

## Profile Configuration
`USERPROFILE.SSO` profile configuration has to be enabled by adding it to `shibboleth.UnverifiedRelyingParty` bean.

|Profile Configuration Bean| Profile Configuration URI | Activated Endpoint |
| ------ | ------ | ------ |
|USERPROFILE.SSO|http://geant.org/ns/profiles/userprofile/sso/browser|/idp/profile/userprofile|


```
<!-- Example of activating USERPROFILE.SSO in relying-party.xml -->
<bean id="shibboleth.UnverifiedRelyingParty" parent="RelyingParty">
  <property name="profileConfigurations">
    <list>
      <bean parent="USERPROFILE.SSO"/>
    </list>
  </property>
</bean>
```

#### Profile configuration options
The configuration options for `USERPROFILE.SSO` are far less than with other SSO profiles as there is really no relying party involved.  
| Name | Type | Default | Description|
| ------ | ------ | ------ | ------ |
|   defaultAuthenticationMethods     |     List\<Principal\>   |        |    Ordered list of Java Principals to be used to select appropriate login flow(s) to attempt.    |
|   authenticationFlows     |     List\<String\>   |        |    List of allowed login flow(s) to attempt.    |
|   postAuthenticationFlows     |   List\<String\>     |        |  Ordered list of profile interceptor flows to run after successful authentication    |
|   forceAuthn     |   Boolean     |  false    |  Disallows use (or reuse) of authentication results and login flows that don't provide a real-time proof of user presence in the login process    |

## Personal Data attributes
The purpose of Personal Data page is to show what attributes of user are stored to IdP. This may mean for instance a certain set of LDAP attributes. The attributes that are resolved and shown in the page are listed in `userprofile.properties` - file. 
| Property Name | Description |
| ------ | ------ |
| `userProfile.idpuserattributes` | Attributes that are presented to user as Personal Data. Comma separated list of attributes ids. |

Depending on deployment and use case, it does not always make sense to use pre-existing attributes. If new attributes are defined they do not need filter rules or protocol specific encoding information. Attributes that are shown are not filtered.

# Personal Data
Once configured, authenticated user is able to review "Personal Data" in endpoint `/idp/profile/userprofile`.

    
![Näyttökuva 2023-8-31 kello 14 38 57](https://github.com/GEANT/shib-idp-profile/assets/14104901/a0668e76-caa4-48f5-a428-f0e7e2a37092)
