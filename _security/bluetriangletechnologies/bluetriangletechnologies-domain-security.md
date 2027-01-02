---
api_specs:
- filename: bluetriangletechnologies-content-security-policies-api-openapi.yml
  format: yaml
  label: Bluetriangletechnologies Content Security Policies API
  slug: bluetriangletechnologies-content-security-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluetriangletechnologies/openapi/bluetriangletechnologies-content-security-policies-api-openapi.yml
- filename: bluetriangletechnologies-event-markers-api-openapi.yml
  format: yaml
  label: Bluetriangletechnologies Event Markers API
  slug: bluetriangletechnologies-event-markers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluetriangletechnologies/openapi/bluetriangletechnologies-event-markers-api-openapi.yml
- filename: bluetriangletechnologies-performance-api-openapi.yml
  format: yaml
  label: Bluetriangletechnologies Performance API
  slug: bluetriangletechnologies-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluetriangletechnologies/openapi/bluetriangletechnologies-performance-api-openapi.yml
- filename: bluetriangletechnologies-resource-api-openapi.yml
  format: yaml
  label: Bluetriangletechnologies Resource API
  slug: bluetriangletechnologies-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluetriangletechnologies/openapi/bluetriangletechnologies-resource-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bluetriangle.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bluetriangletech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - globalsign
  - google
hosts:
- cert_expires: Feb 19 15:32:06 2027 GMT
  host: bluetriangle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 16:03:11 2027 GMT
  host: portal.bluetriangle.com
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
- cert_expires: Feb 25 16:49:16 2027 GMT
  host: api.bluetriangletech.com
  hsts: true
  hsts_max_age: 31536000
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
name: Bluetriangletechnologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bluetriangletechnologies, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bluetriangletechnologies
provider_slug: bluetriangletechnologies
slug: bluetriangletechnologies-domain-security
source_filename: bluetriangletechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bluetriangle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:32:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.bluetriangle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:03:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bluetriangletech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:49:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bluetriangle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  -\
  \ atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bluetriangletech.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bluetriangletechnologies/security/bluetriangletechnologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Analytics
- Revenue Assurance
- Digital Experience
- Artificial Intelligence
---
