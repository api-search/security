---
anonymous_access: false
api_key_in: []
api_specs:
- filename: api360-spl-national-address-openapi.yml
  format: yaml
  label: SPL National Address
  slug: spl-national-address
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-spl-national-address-openapi.yml
- filename: api360-mofeed-employment-services-openapi.yml
  format: yaml
  label: Mofeed Employment Services
  slug: mofeed-employment-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-mofeed-employment-services-openapi.yml
- filename: api360-real-estates-deeds-openapi.yml
  format: yaml
  label: Real Estates Deeds
  slug: real-estates-deeds
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-real-estates-deeds-openapi.yml
- filename: api360-mobile-number-verification-openapi.yml
  format: yaml
  label: Mobile number verification
  slug: mobile-number-verification
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-mobile-number-verification-openapi.yml
- filename: api360-power-of-attorney-openapi.yml
  format: yaml
  label: Power Of Attorney
  slug: power-of-attorney
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-power-of-attorney-openapi.yml
- filename: api360-elm-yakeen-digital-card-openapi.yml
  format: yaml
  label: Elm Yakeen Digital Card
  slug: elm-yakeen-digital-card
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-yakeen-digital-card-openapi.yml
- filename: api360-neotek-open-banking-openapi.yml
  format: yaml
  label: Neotek Open Banking
  slug: neotek-open-banking
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-neotek-open-banking-openapi.yml
- filename: api360-etimad-openapi.yml
  format: yaml
  label: Etimad
  slug: etimad
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-etimad-openapi.yml
- filename: api360-elm-nafath-openapi.yml
  format: yaml
  label: ELM - Nafath
  slug: elm-nafath
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-nafath-openapi.yml
- filename: api360-deewan-sms-openapi.yml
  format: yaml
  label: DEEWAN - SMS
  slug: deewan-sms
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-deewan-sms-openapi.yml
- filename: api360-sdaia-nafath-openapi.yml
  format: yaml
  label: SDAIA Nafath
  slug: sdaia-nafath
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-sdaia-nafath-openapi.yml
- filename: api360-commercial-registration-openapi.yml
  format: yaml
  label: Commercial Registration
  slug: commercial-registration
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-commercial-registration-openapi.yml
- filename: api360-yakeen-openapi.yml
  format: yaml
  label: Yakeen
  slug: yakeen
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-yakeen-openapi.yml
- filename: api360-article-of-association-company-contracts-services-openapi.yml
  format: yaml
  label: Article of Association -Company contracts services
  slug: article-of-association-company-contracts-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-article-of-association-company-contracts-services-openapi.yml
- filename: api360-unifonic-sms-openapi.yml
  format: yaml
  label: UNIFONIC - SMS
  slug: unifonic-sms
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-unifonic-sms-openapi.yml
- filename: api360-elm-otp-openapi.yml
  format: yaml
  label: Elm OTP
  slug: elm-otp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-otp-openapi.yml
auth_types: []
description: Authentication methods as published on the API360 documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: API360 Authentication
name_suffix: Authentication
oauth_flows: []
overview: API360 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: API360
provider_slug: api360
scheme_count: 2
schemes:
- also_accepted: an api360key query parameter (the docs recommend the header, because a URL is written to logs)
  declared_in_contract: true
  evidence: 'Every request to a product carries a credential of the app that makes it: an API key in the api360key header, or an HTTP Basic username and password.'
  header: api360key
  how_to_obtain: Created on the Authorization tab of an app; the platform generates a 64‑character random string and shows it in the app’s Authorization tab.
  location: header
  name: api360key
  type: apiKey
- declared_in_contract: false
  evidence: Authorization Basic and the base64 of username:password only with a credential of type Basic auth
  header: Authorization
  how_to_obtain: Created on the Authorization tab of an app; the platform generates a UUID username and a 64‑character password and shows them in the app’s Authorization tab.
  location: header
  name: basic
  type: http-basic
slug: api360-authentication
source_filename: api360-authentication.yml
source_heading: Authentication Profile
source_url: https://api360.sa/docs/reference/authentication?lang=en
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api360.sa/docs/reference/authentication?lang=en\nsources:\n- https://api360.sa/docs/reference/authentication?lang=en\n- https://api360.sa/docs/reference/authentication\n- https://api360.sa/docs?lang=en\n- https://api360.sa/_sitepages/docs-img/ar/consumer/apps-and-keys/add-auth.png\ndescription: Authentication methods as published on the API360 documentation pages.\nschemes:\n- type: apiKey\n  name: api360key\n  evidence: 'Every request to a product carries a credential of the app that makes it: an API key in the api360key header, or an HTTP Basic username\n    and password.'\n  location: header\n  header: api360key\n  how_to_obtain: Created on the Authorization tab of an app; the platform generates a 64‑character random string and shows it in the app’s Authorization\n    tab.\n  declared_in_contract: true\n  also_accepted: an api360key query parameter (the docs recommend the header, because a URL is written to logs)\n\
  - type: http-basic\n  name: basic\n  evidence: Authorization Basic and the base64 of username:password only with a credential of type Basic auth\n  location: header\n  header: Authorization\n  how_to_obtain: Created on the Authorization tab of an app; the platform generates a UUID username and a 64‑character password and shows them\n    in the app’s Authorization tab.\n  declared_in_contract: false\ndocs: https://api360.sa/docs/reference/authentication?lang=en\nnote: The published contracts declare ApiKeyAuth (api360key header) only; HTTP Basic is documented. The docs state these are the only two ways\n  a product call authenticates.\n"
source_yaml_url: https://artifacts.apis.io/api360/authentication/api360-authentication.yml
summary_line: 2 schemes
tags:
- Saudi Arabia
- API Marketplace
- Government APIs
- Open Banking
- Integration
- Digital Identity
- Business Registry
- National Address
- Employment Verification
- SMS
- Saudi Government
---
