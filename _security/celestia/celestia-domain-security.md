---
api_specs:
- filename: celestia-blob-api-openapi.yml
  format: yaml
  label: Celestia Node Blob API
  slug: celestia-blob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-blob-api-openapi.yml
- filename: celestia-contact-api-openapi.yml
  format: yaml
  label: Celestia Contact API
  slug: celestia-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-contact-api-openapi.yml
- filename: celestia-health-api-openapi.yml
  format: yaml
  label: Celestia Health API
  slug: celestia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-health-api-openapi.yml
- filename: celestia-subscribe-api-openapi.yml
  format: yaml
  label: Celestia Subscribe API
  slug: celestia-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-subscribe-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: celestia.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 07:53:15 2027 GMT
  host: www.celestia.org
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
- cert_expires: Jan 25 07:53:15 2027 GMT
  host: celestia.org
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
- cert_expires: Jan 18 16:49:23 2027 GMT
  host: docs.celestia.org
  hsts: false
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
name: Celestia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Celestia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present.'
provider_name: Celestia
provider_slug: celestia
slug: celestia-domain-security
source_filename: celestia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.celestia.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:53:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: celestia.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:53:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.celestia.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 16:49:23 2027 GMT\n  hsts: false\ndomains:\n- domain: celestia.org\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/celestia/security/celestia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Data Availability
- Web3
- Infrastructure
- Open Source
- JSON-RPC
- Modular Blockchain
- Rollup
- Cryptography
- Developer Tools
---
