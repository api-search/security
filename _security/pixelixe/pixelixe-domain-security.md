---
api_specs:
- filename: pixelixe-authentication-api-openapi.yml
  format: yaml
  label: Pixelixe Authentication API
  slug: pixelixe-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelixe/openapi/pixelixe-authentication-api-openapi.yml
- filename: pixelixe-document-api-openapi.yml
  format: yaml
  label: Pixelixe Document API
  slug: pixelixe-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelixe/openapi/pixelixe-document-api-openapi.yml
- filename: pixelixe-graphic-api-openapi.yml
  format: yaml
  label: Pixelixe Graphic API
  slug: pixelixe-graphic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelixe/openapi/pixelixe-graphic-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pixelixe.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 12:41:37 2027 GMT
  host: www.pixelixe.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 08:56:45 2027 GMT
  host: pixelixe.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 12:44:12 2027 GMT
  host: studio.pixelixe.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pixelixe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixelixe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Pixelixe
provider_slug: pixelixe
slug: pixelixe-domain-security
source_filename: pixelixe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pixelixe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:41:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: pixelixe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:56:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: studio.pixelixe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:44:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: pixelixe.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixelixe/security/pixelixe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Graphics
- Image
---
