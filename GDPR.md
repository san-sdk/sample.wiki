## EU Consent and GDPR

What is GDPR, please refer to [General Data Protection Regulation (GDPR)](https://gdpr.eu/tag/gdpr/)

> If your application is aimed at users other than EU users, you don't need to pay attention to this

If the user agrees to the GDPR agreement
```java
SanAdSdk.notifyConsentStatus(context, true);
```
else

```java
SanAdSdk.notifyConsentStatus(context, false);
```


