---
api_specs:
- filename: kintoolkit-com-discovery-api-openapi.yml
  format: yaml
  label: KinToolkit Discovery API
  slug: kintoolkit-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kintoolkit-com/openapi/kintoolkit-com-discovery-api-openapi.yml
- filename: kintoolkit-com-mcp-api-openapi.yml
  format: yaml
  label: KinToolkit MCP API
  slug: kintoolkit-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kintoolkit-com/openapi/kintoolkit-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: kintoolkit.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: kintoolkit.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 05:07:57 2027 GMT
  host: kintoolkit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KinToolkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KinToolkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: KinToolkit
provider_slug: kintoolkit-com
slug: kintoolkit-com-domain-security
source_filename: kintoolkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kintoolkit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:07:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kintoolkit.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: kintoolkit.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/kintoolkit-com/security/kintoolkit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Healthcare
- Dosage Calculator
- Pediatrics
- Medication
---
