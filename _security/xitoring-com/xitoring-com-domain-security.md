---
api_specs:
- filename: xitoring-com-core-openapi-generated.yml
  format: yaml
  label: Xitoring core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-core-openapi-generated.yml
- filename: xitoring-com-incidents-openapi-generated.yml
  format: yaml
  label: Xitoring Incidents API
  slug: incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-incidents-openapi-generated.yml
- filename: xitoring-com-on-call-openapi-generated.yml
  format: yaml
  label: Xitoring On-Call API
  slug: on-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-on-call-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: xitoring.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 17:44:35 2027 GMT
  host: xitoring.com
  hsts: true
  hsts_max_age: 31536000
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
- host: api.xitoring.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xitoring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xitoring, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Xitoring
provider_slug: xitoring-com
slug: xitoring-com-domain-security
source_filename: xitoring-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xitoring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:44:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.xitoring.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: xitoring.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xitoring-com/security/xitoring-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Monitoring
- DevOps
- Software-as-a-Service
- Infrastructure
- Uptime
- Company
---
