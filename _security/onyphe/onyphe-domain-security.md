---
api_specs:
- filename: onyphe-asd-api-openapi.yml
  format: yaml
  label: ONYPHE ASD API
  slug: onyphe-asd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-asd-api-openapi.yml
- filename: onyphe-discovery-api-openapi.yml
  format: yaml
  label: ONYPHE Discovery API
  slug: onyphe-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-discovery-api-openapi.yml
- filename: onyphe-export-api-openapi.yml
  format: yaml
  label: ONYPHE Export API
  slug: onyphe-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-export-api-openapi.yml
- filename: onyphe-search-api-openapi.yml
  format: yaml
  label: ONYPHE Search API
  slug: onyphe-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: onyphe.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: onyphe.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: onyphe.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  4 23:59:59 2027 GMT
  host: search.onyphe.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  4 23:59:59 2027 GMT
  host: www.onyphe.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ONYPHE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ONYPHE, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ONYPHE
provider_slug: onyphe
slug: onyphe-domain-security
source_filename: onyphe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onyphe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: search.onyphe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.onyphe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: onyphe.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ onyphe.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onyphe/security/onyphe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Attack Surface Management
- Threat Intelligence
- Internet Scanning
- Passive DNS
- Vulnerability Data
---
