---
api_specs:
- filename: zerotrustphysics-com-openapi-generated.yml
  format: yaml
  label: Protocol Company API
  slug: zerotrustphysics-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerotrustphysics-com/openapi/_ae-authored/zerotrustphysics-com-openapi-generated.yml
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
  domain: zerotrustphysics.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 10:39:22 2027 GMT
  host: zerotrustphysics.com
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
- cert_expires: Mar  3 01:12:46 2027 GMT
  host: mcp.zerotrustphysics.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Protocol Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Protocol Company, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Protocol Company
provider_slug: zerotrustphysics-com
slug: zerotrustphysics-com-domain-security
source_filename: zerotrustphysics-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zerotrustphysics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:39:22 2027 GMT\n  hsts: false\n- host: mcp.zerotrustphysics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:12:46 2027 GMT\n  hsts: null\ndomains:\n- domain: zerotrustphysics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerotrustphysics-com/security/zerotrustphysics-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Simulation
- Physics
- Machine Learning
- Enterprise
---
