---
api_specs:
- filename: swagger
  format: yaml
  label: Reverb REST API
  slug: rest-api
  spec_type: OpenAPI
  url: https://reverb.com/swagger
- filename: reverb-accounts-api-openapi.yml
  format: yaml
  label: Reverb Accounts API
  slug: reverb-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-accounts-api-openapi.yml
- filename: reverb-articles-api-openapi.yml
  format: yaml
  label: Reverb Articles API
  slug: reverb-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-articles-api-openapi.yml
- filename: reverb-auth-api-openapi.yml
  format: yaml
  label: Reverb Auth API
  slug: reverb-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-auth-api-openapi.yml
- filename: reverb-autocomplete-api-openapi.yml
  format: yaml
  label: Reverb Autocomplete API
  slug: reverb-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-autocomplete-api-openapi.yml
- filename: reverb-autosuggest-api-openapi.yml
  format: yaml
  label: Reverb Autosuggest API
  slug: reverb-autosuggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-autosuggest-api-openapi.yml
- filename: reverb-braintree-api-openapi.yml
  format: yaml
  label: Reverb Braintree API
  slug: reverb-braintree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-braintree-api-openapi.yml
- filename: reverb-cart-api-openapi.yml
  format: yaml
  label: Reverb Cart API
  slug: reverb-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-cart-api-openapi.yml
- filename: reverb-categories-api-openapi.yml
  format: yaml
  label: Reverb Categories API
  slug: reverb-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-categories-api-openapi.yml
- filename: reverb-collections-api-openapi.yml
  format: yaml
  label: Reverb Collections API
  slug: reverb-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-collections-api-openapi.yml
- filename: reverb-countries-api-openapi.yml
  format: yaml
  label: Reverb Countries API
  slug: reverb-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-countries-api-openapi.yml
- filename: reverb-currencies-api-openapi.yml
  format: yaml
  label: Reverb Currencies API
  slug: reverb-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-currencies-api-openapi.yml
- filename: reverb-listings-api-openapi.yml
  format: yaml
  label: Reverb Listings API
  slug: reverb-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-listings-api-openapi.yml
- filename: reverb-my-api-openapi.yml
  format: yaml
  label: Reverb My API
  slug: reverb-my-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-my-api-openapi.yml
- filename: reverb-payment-methods-api-openapi.yml
  format: yaml
  label: Reverb Payment Methods API
  slug: reverb-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-payment-methods-api-openapi.yml
- filename: reverb-priceguide-api-openapi.yml
  format: yaml
  label: Reverb Priceguide API
  slug: reverb-priceguide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-priceguide-api-openapi.yml
- filename: reverb-push-notifications-api-openapi.yml
  format: yaml
  label: Reverb Push Notifications API
  slug: reverb-push-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-push-notifications-api-openapi.yml
- filename: reverb-reverb-api-api-openapi.yml
  format: yaml
  label: Reverb API
  slug: reverb-reverb-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-reverb-api-api-openapi.yml
- filename: reverb-shipping-api-openapi.yml
  format: yaml
  label: Reverb Shipping API
  slug: reverb-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-shipping-api-openapi.yml
- filename: reverb-shop-api-openapi.yml
  format: yaml
  label: Reverb Shop API
  slug: reverb-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-shop-api-openapi.yml
- filename: reverb-wants-api-openapi.yml
  format: yaml
  label: Reverb Wants API
  slug: reverb-wants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reverb/openapi/reverb-wants-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reverb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - miro
  - slack
hosts:
- cert_expires: Mar  4 19:23:20 2027 GMT
  host: reverb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reverb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reverb, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reverb
provider_slug: reverb
slug: reverb-domain-security
source_filename: reverb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reverb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:23:20 2027 GMT\n  hsts: null\ndomains:\n- domain: reverb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reverb/security/reverb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketplace
- Music
- Instruments
- E-Commerce
---
