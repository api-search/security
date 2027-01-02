---
api_specs:
- filename: inamprotocol-org-openapi-generated.yml
  format: yaml
  label: INAM Protocol API
  slug: inamprotocol-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inamprotocol-org/openapi/_ae-authored/inamprotocol-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: inamprotocol.org
    published: true
  dnssec: true
  dnssec_validated: true
  domain: inamprotocol.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 17:24:11 2027 GMT
  host: inamprotocol.org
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
- cert_expires: Jan 18 10:44:27 2027 GMT
  host: docs.inamprotocol.org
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
- cert_expires: Jan 18 10:25:38 2027 GMT
  host: api.inamprotocol.org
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
name: INAM Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for INAM Protocol, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: INAM Protocol
provider_slug: inamprotocol-org
slug: inamprotocol-org-domain-security
source_filename: inamprotocol-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inamprotocol.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:24:11 2027 GMT\n  hsts: false\n- host: docs.inamprotocol.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:44:27 2027 GMT\n  hsts: false\n- host: api.inamprotocol.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:25:38 2027 GMT\n  hsts: null\ndomains:\n- domain: inamprotocol.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: inamprotocol.org\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/inamprotocol-org/security/inamprotocol-org-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Security
- Verification
- Open Source
- CLI
---
