---
api_specs:
- filename: blumira-health-api-openapi.yml
  format: yaml
  label: Blumira Health API
  slug: blumira-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumira/openapi/blumira-health-api-openapi.yml
- filename: blumira-msp-api-openapi.yml
  format: yaml
  label: Blumira Msp API
  slug: blumira-msp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumira/openapi/blumira-msp-api-openapi.yml
- filename: blumira-org-api-openapi.yml
  format: yaml
  label: Blumira Org API
  slug: blumira-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumira/openapi/blumira-org-api-openapi.yml
- filename: blumira-resolutions-api-openapi.yml
  format: yaml
  label: Blumira Resolutions API
  slug: blumira-resolutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumira/openapi/blumira-resolutions-api-openapi.yml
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
  domain: blumira.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 09:15:22 2027 GMT
  host: www.blumira.com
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
- cert_expires: Feb 13 04:17:53 2027 GMT
  host: api.blumira.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blumira Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blumira, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Blumira
provider_slug: blumira
slug: blumira-domain-security
source_filename: blumira-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blumira.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:15:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.blumira.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:17:53 2027 GMT\n  hsts: null\ndomains:\n- domain: blumira.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blumira/security/blumira-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Software-as-a-Service
- Cloud
- IT
---
