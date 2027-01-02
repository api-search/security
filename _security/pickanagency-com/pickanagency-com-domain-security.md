---
api_specs:
- filename: pickanagency-com-agencies-api-openapi.yml
  format: yaml
  label: Pick an Agency Agencies API
  slug: pickanagency-com-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickanagency-com/openapi/pickanagency-com-agencies-api-openapi.yml
- filename: pickanagency-com-match-api-openapi.yml
  format: yaml
  label: Pick an Agency Match API
  slug: pickanagency-com-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickanagency-com/openapi/pickanagency-com-match-api-openapi.yml
- filename: pickanagency-com-search-api-openapi.yml
  format: yaml
  label: Pick an Agency Search API
  slug: pickanagency-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickanagency-com/openapi/pickanagency-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pickanagency.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 17:30:37 2027 GMT
  host: pickanagency.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 11:54:14 2027 GMT
  host: www.pickanagency.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pick an Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pick an Agency, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pick an Agency
provider_slug: pickanagency-com
slug: pickanagency-com-domain-security
source_filename: pickanagency-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pickanagency.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:30:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.pickanagency.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:54:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pickanagency.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pickanagency-com/security/pickanagency-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Directory
- Agencies
- Software-as-a-Service
---
