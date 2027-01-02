---
api_specs:
- filename: adlumininc-at-risk-assets-api-openapi.yml
  format: yaml
  label: Adlumin At-Risk Assets API
  slug: adlumininc-at-risk-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adlumininc/openapi/adlumininc-at-risk-assets-api-openapi.yml
- filename: adlumininc-compliance-api-openapi.yml
  format: yaml
  label: Adlumin Compliance API
  slug: adlumininc-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adlumininc/openapi/adlumininc-compliance-api-openapi.yml
- filename: adlumininc-detections-api-openapi.yml
  format: yaml
  label: Adlumin Detections API
  slug: adlumininc-detections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adlumininc/openapi/adlumininc-detections-api-openapi.yml
- filename: adlumininc-endpoint-api-openapi.yml
  format: yaml
  label: Adlumin Endpoint API
  slug: adlumininc-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adlumininc/openapi/adlumininc-endpoint-api-openapi.yml
- filename: adlumininc-firewall-api-openapi.yml
  format: yaml
  label: Adlumin Firewall API
  slug: adlumininc-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adlumininc/openapi/adlumininc-firewall-api-openapi.yml
- filename: adlumininc-network-api-openapi.yml
  format: yaml
  label: Adlumin Network API
  slug: adlumininc-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adlumininc/openapi/adlumininc-network-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: n-able.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adlumin.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 06:16:28 2027 GMT
  host: www.n-able.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 02:58:42 2027 GMT
  host: developer.n-able.com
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
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.adlumin.com
  hsts: null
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
name: Adlumin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adlumin, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Adlumin
provider_slug: adlumininc
slug: adlumininc-domain-security
source_filename: adlumininc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.n-able.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:16:28 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developer.n-able.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:58:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.adlumin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: n-able.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: adlumin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adlumininc/security/adlumininc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- Cybersecurity
- Managed Detection and Response
- Extended Detection and Response
- SIEM
- SOAR
- Threat Detection
- Endpoint Security
- Compliance
- Managed Service Providers
- MCP
- Agent-Native
---
