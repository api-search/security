---
api_specs:
- filename: twitr-sh-accounts-api-openapi.yml
  format: yaml
  label: twitr-sh Accounts API
  slug: twitr-sh-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-accounts-api-openapi.yml
- filename: twitr-sh-creator-api-openapi.yml
  format: yaml
  label: twitr-sh Creator API
  slug: twitr-sh-creator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-creator-api-openapi.yml
- filename: twitr-sh-intelligence-api-openapi.yml
  format: yaml
  label: twitr-sh Intelligence API
  slug: twitr-sh-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-intelligence-api-openapi.yml
- filename: twitr-sh-monitors-api-openapi.yml
  format: yaml
  label: twitr-sh Monitors API
  slug: twitr-sh-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-monitors-api-openapi.yml
- filename: twitr-sh-search-api-openapi.yml
  format: yaml
  label: twitr-sh Search API
  slug: twitr-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-search-api-openapi.yml
- filename: twitr-sh-snapshots-api-openapi.yml
  format: yaml
  label: twitr-sh Snapshots API
  slug: twitr-sh-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-snapshots-api-openapi.yml
- filename: twitr-sh-social-api-openapi.yml
  format: yaml
  label: twitr-sh Social API
  slug: twitr-sh-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-social-api-openapi.yml
- filename: twitr-sh-webhooks-api-openapi.yml
  format: yaml
  label: twitr-sh Webhooks API
  slug: twitr-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twitr-sh/openapi/twitr-sh-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: twitr.sh
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 08:51:49 2027 GMT
  host: twitr.sh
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
name: twitr-sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for twitr-sh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: twitr-sh
provider_slug: twitr-sh
slug: twitr-sh-domain-security
source_filename: twitr-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: twitr.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:51:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: twitr.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/twitr-sh/security/twitr-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- X
- Twitter
- Pay-per-call
- Artificial Intelligence
---
