---
api_specs:
- filename: pimloc-account-api-openapi.yml
  format: yaml
  label: Pimloc Account API
  slug: pimloc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pimloc/openapi/pimloc-account-api-openapi.yml
- filename: pimloc-authentication-api-openapi.yml
  format: yaml
  label: Pimloc Authentication API
  slug: pimloc-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pimloc/openapi/pimloc-authentication-api-openapi.yml
- filename: pimloc-media-api-openapi.yml
  format: yaml
  label: Pimloc Media API
  slug: pimloc-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pimloc/openapi/pimloc-media-api-openapi.yml
- filename: pimloc-projects-api-openapi.yml
  format: yaml
  label: Pimloc Projects API
  slug: pimloc-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pimloc/openapi/pimloc-projects-api-openapi.yml
- filename: pimloc-secure-redact-api-api-openapi.yml
  format: yaml
  label: Pimloc Secure Redact API
  slug: pimloc-secure-redact-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pimloc/openapi/pimloc-secure-redact-api-api-openapi.yml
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
  domain: secureredact.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: secureredact.co.uk
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar  2 14:55:47 2027 GMT
  host: www.secureredact.ai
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
- cert_expires: Jan 21 07:31:07 2027 GMT
  host: app.secureredact.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pimloc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pimloc, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pimloc
provider_slug: pimloc
slug: pimloc-domain-security
source_filename: pimloc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.secureredact.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:55:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.secureredact.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:31:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: secureredact.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: secureredact.co.uk\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pimloc/security/pimloc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Privacy
- Video Redaction
- Anonymization
- PII
- Data Protection
- Artificial Intelligence
- Compliance
- Video Analytics
---
