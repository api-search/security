---
api_specs:
- filename: scoopkit-dev-auth-api-openapi.yml
  format: yaml
  label: Scoopkit Auth API
  slug: scoopkit-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-auth-api-openapi.yml
- filename: scoopkit-dev-demo-api-openapi.yml
  format: yaml
  label: Scoopkit Demo API
  slug: scoopkit-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-demo-api-openapi.yml
- filename: scoopkit-dev-events-api-openapi.yml
  format: yaml
  label: Scoopkit Events API
  slug: scoopkit-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-events-api-openapi.yml
- filename: scoopkit-dev-health-api-openapi.yml
  format: yaml
  label: Scoopkit Health API
  slug: scoopkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-health-api-openapi.yml
- filename: scoopkit-dev-search-api-openapi.yml
  format: yaml
  label: Scoopkit Search API
  slug: scoopkit-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-search-api-openapi.yml
- filename: scoopkit-dev-taxonomy-api-openapi.yml
  format: yaml
  label: Scoopkit Taxonomy API
  slug: scoopkit-dev-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-taxonomy-api-openapi.yml
- filename: scoopkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: Scoopkit Webhooks API
  slug: scoopkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scoopkit.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 05:21:37 2027 GMT
  host: scoopkit.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 10:51:47 2027 GMT
  host: api.scoopkit.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Scoopkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scoopkit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Scoopkit
provider_slug: scoopkit-dev
slug: scoopkit-dev-domain-security
source_filename: scoopkit-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scoopkit.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 05:21:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.scoopkit.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:51:47 2027 GMT\n  hsts: null\ndomains:\n- domain: scoopkit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scoopkit-dev/security/scoopkit-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- News
- Event
- Open Source
---
