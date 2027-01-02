---
api_specs:
- filename: godaddy-actions-api-openapi.yml
  format: yaml
  label: GoDaddy Actions API
  slug: godaddy-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-actions-api-openapi.yml
- filename: godaddy-contacts-api-openapi.yml
  format: yaml
  label: GoDaddy Contacts API
  slug: godaddy-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-contacts-api-openapi.yml
- filename: godaddy-domains-api-openapi.yml
  format: yaml
  label: GoDaddy Domains API
  slug: godaddy-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-domains-api-openapi.yml
- filename: godaddy-expiry-auctions-registrar-partners-api-openapi.yml
  format: yaml
  label: 'GoDaddy Expiry Auctions: Registrar Partners API'
  slug: godaddy-expiry-auctions-registrar-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-expiry-auctions-registrar-partners-api-openapi.yml
- filename: godaddy-notifications-api-openapi.yml
  format: yaml
  label: GoDaddy Notifications API
  slug: godaddy-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-notifications-api-openapi.yml
- filename: godaddy-abuse-api-openapi.yml
  format: yaml
  label: GoDaddy Abuse API
  slug: godaddy-abuse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-abuse-api-openapi.yml
- filename: godaddy-agreements-api-openapi.yml
  format: yaml
  label: GoDaddy Agreements API
  slug: godaddy-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-agreements-api-openapi.yml
- filename: godaddy-certificates-api-openapi.yml
  format: yaml
  label: GoDaddy Certificates API
  slug: godaddy-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-certificates-api-openapi.yml
- filename: godaddy-countries-api-openapi.yml
  format: yaml
  label: GoDaddy Countries API
  slug: godaddy-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-countries-api-openapi.yml
- filename: godaddy-customers-api-openapi.yml
  format: yaml
  label: GoDaddy Customers API
  slug: godaddy-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-customers-api-openapi.yml
- filename: godaddy-orders-api-openapi.yml
  format: yaml
  label: GoDaddy Orders API
  slug: godaddy-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-orders-api-openapi.yml
- filename: godaddy-shoppers-api-openapi.yml
  format: yaml
  label: GoDaddy Shoppers API
  slug: godaddy-shoppers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-shoppers-api-openapi.yml
- filename: godaddy-subscriptions-api-openapi.yml
  format: yaml
  label: GoDaddy Subscriptions API
  slug: godaddy-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-subscriptions-api-openapi.yml
- filename: godaddy-discovery-api-openapi.yml
  format: yaml
  label: GoDaddy Discovery API
  slug: godaddy-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-discovery-api-openapi.yml
- filename: godaddy-domain-management-api-openapi.yml
  format: yaml
  label: GoDaddy Domain Management API
  slug: godaddy-domain-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-domain-management-api-openapi.yml
- filename: godaddy-operations-api-openapi.yml
  format: yaml
  label: GoDaddy Operations API
  slug: godaddy-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-operations-api-openapi.yml
- filename: godaddy-records-api-openapi.yml
  format: yaml
  label: GoDaddy Records API
  slug: godaddy-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-records-api-openapi.yml
- filename: godaddy-registration-quotes-api-openapi.yml
  format: yaml
  label: GoDaddy Registration Quotes API
  slug: godaddy-registration-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-registration-quotes-api-openapi.yml
- filename: godaddy-registrations-api-openapi.yml
  format: yaml
  label: GoDaddy Registrations API
  slug: godaddy-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godaddy/openapi/godaddy-registrations-api-openapi.yml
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
  domain: godaddy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May 22 18:56:15 2027 GMT
  host: www.godaddy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 18:56:15 2027 GMT
  host: developer.godaddy.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 18:56:15 2027 GMT
  host: api.godaddy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GoDaddy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoDaddy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GoDaddy
provider_slug: godaddy
slug: godaddy-domain-security
source_filename: godaddy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.godaddy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 18:56:15 2027 GMT\n  hsts: null\n- host: developer.godaddy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 18:56:15 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.godaddy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 18:56:15 2027 GMT\n  hsts: null\ndomains:\n- domain: godaddy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/godaddy/security/godaddy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aftermarket
- Certificates
- DNS
- Domains
- Hosting
- Registrar
---
