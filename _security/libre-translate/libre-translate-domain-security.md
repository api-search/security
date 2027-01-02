---
api_specs:
- filename: libre-translate-misc-api-openapi.yml
  format: yaml
  label: LibreTranslate Misc API
  slug: libre-translate-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libre-translate/openapi/libre-translate-misc-api-openapi.yml
- filename: libre-translate-translate-api-openapi.yml
  format: yaml
  label: LibreTranslate Translate API
  slug: libre-translate-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libre-translate/openapi/libre-translate-translate-api-openapi.yml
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
  domain: libretranslate.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 02:51:35 2027 GMT
  host: libretranslate.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LibreTranslate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LibreTranslate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LibreTranslate
provider_slug: libre-translate
slug: libre-translate-domain-security
source_filename: libre-translate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: libretranslate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:51:35 2027 GMT\n  hsts: false\ndomains:\n- domain: libretranslate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/libre-translate/security/libre-translate-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Translation
- Machine Translation
- Natural Language Processing
- Open Source
- Self-Hosted
---
