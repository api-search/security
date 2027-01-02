---
api_specs:
- filename: findprint-app-guardian-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools Guardian API
  slug: findprint-app-guardian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-guardian-api-openapi.yml
- filename: findprint-app-market-references-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools Market references API
  slug: findprint-app-market-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-market-references-api-openapi.yml
- filename: findprint-app-seo-and-web-audits-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools SEO and web audits API
  slug: findprint-app-seo-and-web-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-seo-and-web-audits-api-openapi.yml
- filename: findprint-app-vanguard-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools Vanguard API
  slug: findprint-app-vanguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-vanguard-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: findprint.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 21:26:02 2027 GMT
  host: findprint.app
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FindPrint Website Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FindPrint Website Tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: FindPrint Website Tools
provider_slug: findprint-app
slug: findprint-app-domain-security
source_filename: findprint-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: findprint.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:26:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: findprint.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/findprint-app/security/findprint-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Website Audit
- Cybersecurity
- Competitor Intelligence
- SEO
- Accessibility
- Performance
- Privacy
- Analytics
---
