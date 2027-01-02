---
api_specs:
- filename: sectora-io-sca-api-openapi.yml
  format: yaml
  label: Sectora SCA API
  slug: sectora-io-sca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-sca-api-openapi.yml
- filename: sectora-io-scans-api-openapi.yml
  format: yaml
  label: Sectora Scans API
  slug: sectora-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-scans-api-openapi.yml
- filename: sectora-io-secrets-api-openapi.yml
  format: yaml
  label: Sectora Secrets API
  slug: sectora-io-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-secrets-api-openapi.yml
- filename: sectora-io-vulnerabilities-api-openapi.yml
  format: yaml
  label: Sectora Vulnerabilities API
  slug: sectora-io-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sectora.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 21:48:06 2027 GMT
  host: sectora.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 15:30:31 2027 GMT
  host: api.sectora.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 02:20:07 2027 GMT
  host: api-staging.sectora.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sectora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sectora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sectora
provider_slug: sectora-io
slug: sectora-io-domain-security
source_filename: sectora-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sectora.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sectora.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:30:31 2027 GMT\n  hsts: null\n- host: api-staging.sectora.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:20:07 2027 GMT\n  hsts: null\ndomains:\n- domain: sectora.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sectora-io/security/sectora-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Application Security
- SAST
- DAST
- WAF
- Browser Shield
- Supply Chain Security
- API Security
- Threat Intelligence
---
