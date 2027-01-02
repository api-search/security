---
api_specs:
- filename: prooftask-com-c-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery C API
  slug: prooftask-com-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-c-api-openapi.yml
- filename: prooftask-com-discover-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery Discover API
  slug: prooftask-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-discover-api-openapi.yml
- filename: prooftask-com-public-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery Public API
  slug: prooftask-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-public-api-openapi.yml
- filename: prooftask-com-well-known-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery .well Known API
  slug: prooftask-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prooftask.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 06:56:01 2027 GMT
  host: prooftask.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProofTask | Client approval and proof of delivery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProofTask | Client approval and proof of delivery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ProofTask | Client approval and proof of delivery
provider_slug: prooftask-com
slug: prooftask-com-domain-security
source_filename: prooftask-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prooftask.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:56:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prooftask.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prooftask-com/security/prooftask-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Approval
- Delivery
- OutcomePricing
- SaaS
---
