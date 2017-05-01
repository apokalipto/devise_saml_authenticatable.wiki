Thanks to [@taylor01](https://github.com/apokalipto/devise_saml_authenticatable/issues/77#issuecomment-282336008) for this setup.

## Okta configuration

Here is a screenshot of a working Okta configuration for a local dev/test configuration:

![okta configuration](https://cloud.githubusercontent.com/assets/2060264/23311542/72231386-fa84-11e6-9436-d88904bb7378.png)

## attribute-map.yml

```yaml
# "urn:mace:dir:attribute-def:uid": "user_name"
# "urn:mace:dir:attribute-def:email": "email"
"last_name": "last_name"
"first_name": "first_name"
```