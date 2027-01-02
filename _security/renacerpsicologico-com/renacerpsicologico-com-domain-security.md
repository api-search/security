---
api_specs:
- filename: renacerpsicologico-com-blog-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Blog API
  slug: renacerpsicologico-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-blog-api-openapi.yml
- filename: renacerpsicologico-com-health-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Health API
  slug: renacerpsicologico-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-health-api-openapi.yml
- filename: renacerpsicologico-com-info-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Info API
  slug: renacerpsicologico-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-info-api-openapi.yml
- filename: renacerpsicologico-com-services-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Services API
  slug: renacerpsicologico-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - a2a
      target: www.renacerpsicologico.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: renacerpsicologico.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 02:53:43 2027 GMT
  host: www.renacerpsicologico.com
  hsts: true
  hsts_max_age: 63072000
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
name: Renacer Psicológico Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Renacer Psicológico, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Renacer Psicológico
provider_slug: renacerpsicologico-com
slug: renacerpsicologico-com-domain-security
source_filename: renacerpsicologico-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.renacerpsicologico.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:53:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: renacerpsicologico.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.renacerpsicologico.com\n      alpn:\n      - h2\n      - a2a\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/renacerpsicologico-com/security/renacerpsicologico-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Psychology
- Telehealth
- Therapy
- Mental Health
- Online-Services
---
