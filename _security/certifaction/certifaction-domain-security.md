---
api_specs:
- filename: certifaction-account-api-openapi.yml
  format: yaml
  label: Certifaction Account API
  slug: certifaction-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifaction/openapi/certifaction-account-api-openapi.yml
- filename: certifaction-documents-api-openapi.yml
  format: yaml
  label: Certifaction Documents API
  slug: certifaction-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifaction/openapi/certifaction-documents-api-openapi.yml
- filename: certifaction-organization-api-openapi.yml
  format: yaml
  label: Certifaction Organization API
  slug: certifaction-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifaction/openapi/certifaction-organization-api-openapi.yml
- filename: certifaction-server-api-openapi.yml
  format: yaml
  label: Certifaction Server API
  slug: certifaction-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifaction/openapi/certifaction-server-api-openapi.yml
- filename: certifaction-signing-api-openapi.yml
  format: yaml
  label: Certifaction Signing API
  slug: certifaction-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifaction/openapi/certifaction-signing-api-openapi.yml
- filename: certifaction-teamspace-api-openapi.yml
  format: yaml
  label: Certifaction Teamspace API
  slug: certifaction-teamspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifaction/openapi/certifaction-teamspace-api-openapi.yml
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
  domain: certifaction.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: certifaction.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 00:37:49 2027 GMT
  host: certifaction.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 04:58:35 2027 GMT
  host: developers.certifaction.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 13:19:44 2027 GMT
  host: api.certifaction.io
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
name: Certifaction Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Certifaction, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Certifaction
provider_slug: certifaction
slug: certifaction-domain-security
source_filename: certifaction-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: certifaction.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:37:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developers.certifaction.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:58:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.certifaction.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:19:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: certifaction.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: certifaction.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/certifaction/security/certifaction-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ai Enterprise Software
- E-Signature
- Digital Signature
- Qualified Electronic Signature
- eIDAS
- Privacy
- Compliance
- Identity Verification
- Switzerland
---
