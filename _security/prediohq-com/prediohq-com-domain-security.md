---
api_specs:
- filename: prediohq-com-inmueble-api-openapi.yml
  format: yaml
  label: Predio Inmueble API
  slug: prediohq-com-inmueble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prediohq-com/openapi/prediohq-com-inmueble-api-openapi.yml
- filename: prediohq-com-operaci-n-api-openapi.yml
  format: yaml
  label: Predio Operación API
  slug: prediohq-com-operaci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prediohq-com/openapi/prediohq-com-operaci-n-api-openapi.yml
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
  domain: prediohq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 15:14:44 2027 GMT
  host: prediohq.com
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
- cert_expires: Jan 23 15:14:44 2027 GMT
  host: api.prediohq.com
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
name: Predio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Predio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Predio
provider_slug: prediohq-com
slug: prediohq-com-domain-security
source_filename: prediohq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prediohq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:14:44 2027 GMT\n  hsts: false\n- host: api.prediohq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:14:44 2027 GMT\n  hsts: null\ndomains:\n- domain: prediohq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prediohq-com/security/prediohq-com-domain-security.yml
summary_line: TLSv1.3
tags:
- PropTech
- Real Estate
- Data API
- Spanish Cadastre
- MCP
---
