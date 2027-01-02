---
api_specs:
- filename: seal-net-abuse-api-openapi.yml
  format: yaml
  label: SEAL Abuse API
  slug: seal-net-abuse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-abuse-api-openapi.yml
- filename: seal-net-billing-api-openapi.yml
  format: yaml
  label: SEAL Billing API
  slug: seal-net-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-billing-api-openapi.yml
- filename: seal-net-clients-api-openapi.yml
  format: yaml
  label: SEAL Clients API
  slug: seal-net-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-clients-api-openapi.yml
- filename: seal-net-intake-api-openapi.yml
  format: yaml
  label: SEAL Intake API
  slug: seal-net-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-intake-api-openapi.yml
- filename: seal-net-lease-api-openapi.yml
  format: yaml
  label: SEAL Lease API
  slug: seal-net-lease-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-lease-api-openapi.yml
- filename: seal-net-letters-api-openapi.yml
  format: yaml
  label: SEAL Letters API
  slug: seal-net-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-letters-api-openapi.yml
- filename: seal-net-seal-api-openapi.yml
  format: yaml
  label: SEAL Seal API
  slug: seal-net-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-seal-api-openapi.yml
- filename: seal-net-upload-api-openapi.yml
  format: yaml
  label: SEAL Upload API
  slug: seal-net-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: seal.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 02:26:42 2027 GMT
  host: seal.net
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
- cert_expires: Mar  8 10:56:04 2027 GMT
  host: api.seal.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SEAL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEAL, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SEAL
provider_slug: seal-net
slug: seal-net-domain-security
source_filename: seal-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seal.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:26:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.seal.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:56:04 2027 GMT\n  hsts: null\ndomains:\n- domain: seal.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seal-net/security/seal-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Transfer
- Encrypted Sharing
- AI Agents
- Secure Document Sharing
- CLI
- SDK
---
