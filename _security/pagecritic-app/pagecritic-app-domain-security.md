---
api_specs:
- filename: pagecritic-app-audit-api-openapi.yml
  format: yaml
  label: PageCritic Audit API
  slug: pagecritic-app-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-audit-api-openapi.yml
- filename: pagecritic-app-credits-api-openapi.yml
  format: yaml
  label: PageCritic Credits API
  slug: pagecritic-app-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-credits-api-openapi.yml
- filename: pagecritic-app-keys-api-openapi.yml
  format: yaml
  label: PageCritic Keys API
  slug: pagecritic-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-keys-api-openapi.yml
- filename: pagecritic-app-readiness-api-openapi.yml
  format: yaml
  label: PageCritic Readiness API
  slug: pagecritic-app-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-readiness-api-openapi.yml
- filename: pagecritic-app-recheck-api-openapi.yml
  format: yaml
  label: PageCritic Recheck API
  slug: pagecritic-app-recheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-recheck-api-openapi.yml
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
  domain: pagecritic.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 02:20:39 2027 GMT
  host: pagecritic.app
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
name: PageCritic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PageCritic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PageCritic
provider_slug: pagecritic-app
slug: pagecritic-app-domain-security
source_filename: pagecritic-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagecritic.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 02:20:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pagecritic.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagecritic-app/security/pagecritic-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Landing Pages
- Audit
- Software-as-a-Service
---
