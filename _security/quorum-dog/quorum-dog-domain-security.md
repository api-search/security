---
api_specs:
- filename: quorum-dog-deliberation-api-openapi.yml
  format: yaml
  label: Quorum Deliberation API
  slug: quorum-dog-deliberation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-deliberation-api-openapi.yml
- filename: quorum-dog-discovery-api-openapi.yml
  format: yaml
  label: Quorum Discovery API
  slug: quorum-dog-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-discovery-api-openapi.yml
- filename: quorum-dog-modes-api-openapi.yml
  format: yaml
  label: Quorum Modes API
  slug: quorum-dog-modes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-modes-api-openapi.yml
- filename: quorum-dog-receipts-api-openapi.yml
  format: yaml
  label: Quorum Receipts API
  slug: quorum-dog-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-receipts-api-openapi.yml
- filename: quorum-dog-testing-api-openapi.yml
  format: yaml
  label: Quorum Testing API
  slug: quorum-dog-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-testing-api-openapi.yml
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
  domain: quorum.dog
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quorumllm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 00:27:56 2027 GMT
  host: quorum.dog
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 14:07:58 2027 GMT
  host: www.quorum.dog
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 08:54:06 2027 GMT
  host: www.quorumllm.com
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
name: Quorum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quorum, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quorum
provider_slug: quorum-dog
slug: quorum-dog-domain-security
source_filename: quorum-dog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quorum.dog\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:27:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.quorum.dog\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:07:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.quorumllm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:54:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quorum.dog\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ quorumllm.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quorum-dog/security/quorum-dog-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Deliberation
- Multi‑model AI
- Developer Tools
---
