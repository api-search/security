---
api_specs:
- filename: amiibo-amiibo-api-openapi.yml
  format: yaml
  label: Amiibo API Amiibo API
  slug: amiibo-amiibo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amiibo/openapi/amiibo-amiibo-api-openapi.yml
- filename: amiibo-metadata-api-openapi.yml
  format: yaml
  label: Amiibo API Metadata API
  slug: amiibo-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amiibo/openapi/amiibo-metadata-api-openapi.yml
- filename: amiibo-reference-api-openapi.yml
  format: yaml
  label: Amiibo API Reference API
  slug: amiibo-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amiibo/openapi/amiibo-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amiiboapi.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  6 17:32:05 2027 GMT
  host: amiiboapi.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amiibo API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amiibo API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Amiibo API
provider_slug: amiibo
slug: amiibo-domain-security
source_filename: amiibo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amiiboapi.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 17:32:05 2027 GMT\n  hsts: false\ndomains:\n- domain: amiiboapi.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amiibo/security/amiibo-domain-security.yml
summary_line: TLSv1.3
tags:
- Nintendo
- Amiibo
- Gaming
- Figures
- Characters
- Video Games
- REST
---
