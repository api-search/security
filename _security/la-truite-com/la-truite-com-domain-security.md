---
api_specs:
- filename: la-truite-com-beschikbaarheid-api-openapi.yml
  format: yaml
  label: La Truite d'Argent Beschikbaarheid API
  slug: la-truite-com-beschikbaarheid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-truite-com/openapi/la-truite-com-beschikbaarheid-api-openapi.yml
- filename: la-truite-com-boeken-api-openapi.yml
  format: yaml
  label: La Truite d'Argent Boeken API
  slug: la-truite-com-boeken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-truite-com/openapi/la-truite-com-boeken-api-openapi.yml
- filename: la-truite-com-informatie-api-openapi.yml
  format: yaml
  label: La Truite d'Argent Informatie API
  slug: la-truite-com-informatie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-truite-com/openapi/la-truite-com-informatie-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: la-truite.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 17:58:37 2027 GMT
  host: www.la-truite.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: La Truite d'Argent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for La Truite d''Argent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: La Truite d'Argent
provider_slug: la-truite-com
slug: la-truite-com-domain-security
source_filename: la-truite-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.la-truite.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:58:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: la-truite.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/la-truite-com/security/la-truite-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hospitality
- Travel
- Boutique
- Romantic Getaway
- Ardennes
---
