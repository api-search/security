---
api_specs:
- filename: blueshiftlabs-blueshiftlabs-api-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Blueshiftlabs API
  slug: blueshiftlabs-blueshiftlabs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-blueshiftlabs-api-api-openapi.yml
- filename: blueshiftlabs-campaigns-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Campaigns API
  slug: blueshiftlabs-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-campaigns-api-openapi.yml
- filename: blueshiftlabs-campaigns-json-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Campaigns.json API
  slug: blueshiftlabs-campaigns-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-campaigns-json-api-openapi.yml
- filename: blueshiftlabs-custom-user-lists-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Custom User Lists API
  slug: blueshiftlabs-custom-user-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-custom-user-lists-api-openapi.yml
- filename: blueshiftlabs-customer-group-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Customer Group API
  slug: blueshiftlabs-customer-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-customer-group-api-openapi.yml
- filename: blueshiftlabs-customers-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Customers API
  slug: blueshiftlabs-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-customers-api-openapi.yml
- filename: blueshiftlabs-emails-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Emails API
  slug: blueshiftlabs-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-emails-api-openapi.yml
- filename: blueshiftlabs-event-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Event API
  slug: blueshiftlabs-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-event-api-openapi.yml
- filename: blueshiftlabs-interests-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Interests API
  slug: blueshiftlabs-interests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-interests-api-openapi.yml
- filename: blueshiftlabs-list-api-openapi.yml
  format: yaml
  label: Blueshiftlabs List API
  slug: blueshiftlabs-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-list-api-openapi.yml
- filename: blueshiftlabs-live-activity-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Live Activity API
  slug: blueshiftlabs-live-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-live-activity-api-openapi.yml
- filename: blueshiftlabs-live-api-openapi.yml
  format: yaml
  label: Blueshiftlabs Live API
  slug: blueshiftlabs-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueshiftlabs/openapi/blueshiftlabs-live-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blueshift.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getblueshift.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 09:15:48 2027 GMT
  host: blueshift.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 14:04:10 2027 GMT
  host: developer.blueshift.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 24 01:00:20 2027 GMT
  host: api.getblueshift.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blueshiftlabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blueshiftlabs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Blueshiftlabs
provider_slug: blueshiftlabs
slug: blueshiftlabs-domain-security
source_filename: blueshiftlabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blueshift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:15:48 2027 GMT\n  hsts: false\n- host: developer.blueshift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:04:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getblueshift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 01:00:20 2027 GMT\n  hsts: null\ndomains:\n- domain: blueshift.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getblueshift.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blueshiftlabs/security/blueshiftlabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Marketing
- Customer Engagement
- Consumer
---
