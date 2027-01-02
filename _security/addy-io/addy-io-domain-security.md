---
api_specs:
- filename: addy-io-account-details-api-openapi.yml
  format: yaml
  label: addy.io Account Details API
  slug: addy-io-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-account-details-api-openapi.yml
- filename: addy-io-account-notifications-api-openapi.yml
  format: yaml
  label: addy.io Account Notifications API
  slug: addy-io-account-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-account-notifications-api-openapi.yml
- filename: addy-io-alias-bulk-actions-api-openapi.yml
  format: yaml
  label: addy.io Alias Bulk Actions API
  slug: addy-io-alias-bulk-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-alias-bulk-actions-api-openapi.yml
- filename: addy-io-aliases-api-openapi.yml
  format: yaml
  label: addy.io Aliases API
  slug: addy-io-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-aliases-api-openapi.yml
- filename: addy-io-api-token-api-openapi.yml
  format: yaml
  label: addy.io API Token API
  slug: addy-io-api-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-api-token-api-openapi.yml
- filename: addy-io-app-version-api-openapi.yml
  format: yaml
  label: addy.io App Version API
  slug: addy-io-app-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-app-version-api-openapi.yml
- filename: addy-io-blocklist-api-openapi.yml
  format: yaml
  label: addy.io Blocklist API
  slug: addy-io-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-blocklist-api-openapi.yml
- filename: addy-io-domain-options-api-openapi.yml
  format: yaml
  label: addy.io Domain Options API
  slug: addy-io-domain-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-domain-options-api-openapi.yml
- filename: addy-io-domains-api-openapi.yml
  format: yaml
  label: addy.io Domains API
  slug: addy-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-domains-api-openapi.yml
- filename: addy-io-endpoints-api-openapi.yml
  format: yaml
  label: addy.io Endpoints API
  slug: addy-io-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-endpoints-api-openapi.yml
- filename: addy-io-failed-deliveries-api-openapi.yml
  format: yaml
  label: addy.io Failed Deliveries API
  slug: addy-io-failed-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-failed-deliveries-api-openapi.yml
- filename: addy-io-labels-api-openapi.yml
  format: yaml
  label: addy.io Labels API
  slug: addy-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-labels-api-openapi.yml
- filename: addy-io-recipients-api-openapi.yml
  format: yaml
  label: addy.io Recipients API
  slug: addy-io-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-recipients-api-openapi.yml
- filename: addy-io-rules-api-openapi.yml
  format: yaml
  label: addy.io Rules API
  slug: addy-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-rules-api-openapi.yml
- filename: addy-io-usernames-api-openapi.yml
  format: yaml
  label: addy.io Usernames API
  slug: addy-io-usernames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-usernames-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:caapolicy@addy.io"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: addy.io
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 23 20:27:36 2027 GMT
  host: app.addy.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: addy.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for addy.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: addy.io
provider_slug: addy-io
slug: addy-io-domain-security
source_filename: addy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: app.addy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:27:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: addy.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:caapolicy@addy.io\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/addy-io/security/addy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Email
- Address
- Software-as-a-Service
- Web App
---
