---
api_specs:
- filename: alma-food-discovery-api-openapi.yml
  format: yaml
  label: Alma Discovery API
  slug: alma-food-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alma-food/openapi/alma-food-discovery-api-openapi.yml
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
  domain: alma.food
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
- cert_expires: Jul  3 08:45:38 2027 GMT
  host: alma.food
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  3 08:45:38 2027 GMT
  host: www.alma.food
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Alma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alma, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alma
provider_slug: alma-food
slug: alma-food-domain-security
source_filename: alma-food-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alma.food\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 08:45:38 2027 GMT\n  hsts: false\n- host: www.alma.food\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 08:45:38 2027 GMT\n  hsts: false\ndomains:\n- domain: alma.food\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alma-food/security/alma-food-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Nutrition
- Artificial Intelligence
- Health
- Food Tracking
- Personalization
- Company
---
