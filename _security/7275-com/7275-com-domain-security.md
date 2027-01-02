---
api_specs:
- filename: 7275-com-activity-api-openapi.yml
  format: yaml
  label: DEXUN Inc Activity API
  slug: 7275-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7275-com/openapi/7275-com-activity-api-openapi.yml
- filename: 7275-com-identity-api-openapi.yml
  format: yaml
  label: DEXUN Inc Identity API
  slug: 7275-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7275-com/openapi/7275-com-identity-api-openapi.yml
- filename: 7275-com-keys-api-openapi.yml
  format: yaml
  label: DEXUN Inc Keys API
  slug: 7275-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7275-com/openapi/7275-com-keys-api-openapi.yml
- filename: 7275-com-public-api-openapi.yml
  format: yaml
  label: DEXUN Inc Public API
  slug: 7275-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7275-com/openapi/7275-com-public-api-openapi.yml
- filename: 7275-com-quota-api-openapi.yml
  format: yaml
  label: DEXUN Inc Quota API
  slug: 7275-com-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7275-com/openapi/7275-com-quota-api-openapi.yml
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
  domain: 7275.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 11:45:13 2027 GMT
  host: 7275.com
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
- cert_expires: Feb 19 11:45:13 2027 GMT
  host: www.7275.com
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
- cert_expires: Feb 19 11:45:13 2027 GMT
  host: app.7275.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DEXUN Inc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DEXUN Inc, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DEXUN Inc
provider_slug: 7275-com
slug: 7275-com-domain-security
source_filename: 7275-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 7275.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:45:13 2027 GMT\n  hsts: false\n- host: www.7275.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:45:13 2027 GMT\n  hsts: false\n- host: app.7275.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:45:13 2027 GMT\n  hsts: false\ndomains:\n- domain: 7275.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/7275-com/security/7275-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Artificial Intelligence
- Marketing
- Multi-Account
- Automation
---
