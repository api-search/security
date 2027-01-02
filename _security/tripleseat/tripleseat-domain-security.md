---
api_specs:
- filename: tripleseat-accounts-api-openapi.yml
  format: yaml
  label: Tripleseat Accounts API
  slug: tripleseat-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripleseat/openapi/tripleseat-accounts-api-openapi.yml
- filename: tripleseat-contacts-api-openapi.yml
  format: yaml
  label: Tripleseat Contacts API
  slug: tripleseat-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripleseat/openapi/tripleseat-contacts-api-openapi.yml
- filename: tripleseat-events-api-openapi.yml
  format: yaml
  label: Tripleseat Events API
  slug: tripleseat-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripleseat/openapi/tripleseat-events-api-openapi.yml
- filename: tripleseat-leads-api-openapi.yml
  format: yaml
  label: Tripleseat Leads API
  slug: tripleseat-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripleseat/openapi/tripleseat-leads-api-openapi.yml
- filename: tripleseat-locations-api-openapi.yml
  format: yaml
  label: Tripleseat Locations API
  slug: tripleseat-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripleseat/openapi/tripleseat-locations-api-openapi.yml
- filename: tripleseat-sites-api-openapi.yml
  format: yaml
  label: Tripleseat Sites API
  slug: tripleseat-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripleseat/openapi/tripleseat-sites-api-openapi.yml
- filename: tripleseat-users-api-openapi.yml
  format: yaml
  label: Tripleseat Users API
  slug: tripleseat-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripleseat/openapi/tripleseat-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tripleseat.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Feb 12 10:29:59 2027 GMT
  host: tripleseat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:39:48 2027 GMT
  host: support.tripleseat.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 18:21:54 2027 GMT
  host: api.tripleseat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tripleseat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tripleseat, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tripleseat
provider_slug: tripleseat
slug: tripleseat-domain-security
source_filename: tripleseat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tripleseat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:29:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: support.tripleseat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:39:48 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.tripleseat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 18:21:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tripleseat.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tripleseat/security/tripleseat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Event
- Catering
- Leads
- Webhook
- Sales
---
