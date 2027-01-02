---
api_specs:
- filename: de-linker-com-grid-compliance-api-openapi.yml
  format: yaml
  label: EU Grid Compliance API
  slug: grid-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-grid-compliance-api-openapi.yml
- filename: de-linker-com-commercial-catalog-api-openapi.yml
  format: yaml
  label: EU C&I BESS Equipment Specifications API
  slug: commercial-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-commercial-catalog-api-openapi.yml
- filename: de-linker-com-compatibility-api-openapi.yml
  format: yaml
  label: Inverter-Battery Compatibility API
  slug: compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-compatibility-api-openapi.yml
- filename: de-linker-com-customs-adr-api-openapi.yml
  format: yaml
  label: EU Customs & ADR Classification API
  slug: customs-adr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-customs-adr-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: de-linker.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 04:38:46 2027 GMT
  host: de-linker.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 09:28:20 2027 GMT
  host: eu-bess-grid-mcp.srchesterjohn.workers.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Linker Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linker Technology, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Linker Technology
provider_slug: de-linker-com
slug: de-linker-com-domain-security
source_filename: de-linker-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: de-linker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:38:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eu-bess-grid-mcp.srchesterjohn.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:28:20 2027 GMT\n  hsts: false\ndomains:\n- domain: de-linker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n\
  \  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/de-linker-com/security/de-linker-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Solar
- Storage
- Inverters
- Batteries
- Battery Energy Storage
- Grid Compliance
- Regulatory
- MCP
---
