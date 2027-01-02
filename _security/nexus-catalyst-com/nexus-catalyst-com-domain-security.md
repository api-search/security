---
api_specs:
- filename: nexus-catalyst-com-openapi-generated.yml
  format: yaml
  label: Nexus-Catalyst API
  slug: nexus-catalyst-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexus-catalyst-com/openapi/_ae-authored/nexus-catalyst-com-openapi-generated.yml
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
  domain: nexus-catalyst.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 18 06:40:58 2027 GMT
  host: nexus-catalyst.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 06:40:58 2027 GMT
  host: docs.nexus-catalyst.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: mcp.nexus-catalyst.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nexus-Catalyst Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nexus-Catalyst, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nexus-Catalyst
provider_slug: nexus-catalyst-com
slug: nexus-catalyst-com-domain-security
source_filename: nexus-catalyst-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nexus-catalyst.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 06:40:58 2027 GMT\n  hsts: false\n- host: docs.nexus-catalyst.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 06:40:58 2027 GMT\n  hsts: false\n- host: mcp.nexus-catalyst.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: nexus-catalyst.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nexus-catalyst-com/security/nexus-catalyst-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Memory
- Platform
- MCP
- Integration
- Company
---
