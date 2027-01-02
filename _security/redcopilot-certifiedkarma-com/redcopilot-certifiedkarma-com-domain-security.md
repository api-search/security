---
api_specs:
- filename: redcopilot-certifiedkarma-com-openapi-generated.yml
  format: yaml
  label: RedCopilot API
  slug: redcopilot-certifiedkarma-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redcopilot-certifiedkarma-com/openapi/_ae-authored/redcopilot-certifiedkarma-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: certifiedkarma.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 15:13:31 2027 GMT
  host: redcopilot.certifiedkarma.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RedCopilot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RedCopilot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RedCopilot
provider_slug: redcopilot-certifiedkarma-com
slug: redcopilot-certifiedkarma-com-domain-security
source_filename: redcopilot-certifiedkarma-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: redcopilot.certifiedkarma.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:13:31 2027 GMT\n  hsts: false\ndomains:\n- domain: certifiedkarma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/redcopilot-certifiedkarma-com/security/redcopilot-certifiedkarma-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Reddit
- Marketing
- AI Chat
- Team
- Software-as-a-Service
---
