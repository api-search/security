---
api_specs:
- filename: vwo-campaigns-api-openapi.yml
  format: yaml
  label: VWO Campaigns API
  slug: vwo-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vwo/openapi/vwo-campaigns-api-openapi.yml
- filename: vwo-feature-flags-api-openapi.yml
  format: yaml
  label: VWO Feature Flags API
  slug: vwo-feature-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vwo/openapi/vwo-feature-flags-api-openapi.yml
- filename: vwo-reports-api-openapi.yml
  format: yaml
  label: VWO Reports API
  slug: vwo-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vwo/openapi/vwo-reports-api-openapi.yml
- filename: vwo-websites-api-openapi.yml
  format: yaml
  label: VWO Websites API
  slug: vwo-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vwo/openapi/vwo-websites-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vwo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - hubspot
  - microsoft
  - slack
hosts:
- cert_expires: Mar  7 14:53:29 2027 GMT
  host: vwo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 05:54:22 2027 GMT
  host: developers.vwo.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 09:16:18 2027 GMT
  host: app.vwo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: VWO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VWO, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VWO
provider_slug: vwo
slug: vwo-domain-security
source_filename: vwo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vwo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:53:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.vwo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:54:22 2027 GMT\n  hsts: null\n- host: app.vwo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:16:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vwo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - slack\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vwo/security/vwo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Experimentation
- A/B Testing
- Personalization
- Conversion Optimization
- Feature Flags
---
