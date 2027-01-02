---
api_specs:
- filename: playablegift-com-agent-api-openapi.yml
  format: yaml
  label: Playable Gift Agent API
  slug: playablegift-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-agent-api-openapi.yml
- filename: playablegift-com-make-api-openapi.yml
  format: yaml
  label: Playable Gift Make API
  slug: playablegift-com-make-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-make-api-openapi.yml
- filename: playablegift-com-preview-api-openapi.yml
  format: yaml
  label: Playable Gift Preview API
  slug: playablegift-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-preview-api-openapi.yml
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
  domain: playablegift.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 10:48:39 2027 GMT
  host: playablegift.com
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
name: Playable Gift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Playable Gift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Playable Gift
provider_slug: playablegift-com
slug: playablegift-com-domain-security
source_filename: playablegift-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playablegift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:48:39 2027 GMT\n  hsts: false\ndomains:\n- domain: playablegift.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playablegift-com/security/playablegift-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Gaming
- Artificial Intelligence
- Personalization
- Web
---
