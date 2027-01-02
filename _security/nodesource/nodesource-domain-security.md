---
api_specs:
- filename: nodesource-openapi-generated.yml
  format: yaml
  label: NodeSource API
  slug: nodesource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodesource/openapi/_ae-authored/nodesource-openapi-generated.yml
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
  domain: nodesource.com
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
- cert_expires: Jun  4 01:17:04 2027 GMT
  host: www.nodesource.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun  4 01:17:04 2027 GMT
  host: docs.nodesource.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 30 16:34:23 2027 GMT
  host: deb.nodesource.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NodeSource Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NodeSource, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NodeSource
provider_slug: nodesource
slug: nodesource-domain-security
source_filename: nodesource-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nodesource.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  4 01:17:04 2027 GMT\n  hsts: false\n- host: docs.nodesource.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  4 01:17:04 2027 GMT\n  hsts: false\n- host: deb.nodesource.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:34:23 2027 GMT\n  hsts: false\ndomains:\n- domain: nodesource.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/nodesource/security/nodesource-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Node.js
- Enterprise
- Monitoring
- Security
- Performance
---
