---
api_specs:
- filename: thepantrybutler-com-capture-api-openapi.yml
  format: yaml
  label: The Pantry Butler Capture API
  slug: thepantrybutler-com-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-capture-api-openapi.yml
- filename: thepantrybutler-com-cook-tonight-api-openapi.yml
  format: yaml
  label: The Pantry Butler Cook Tonight API
  slug: thepantrybutler-com-cook-tonight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-cook-tonight-api-openapi.yml
- filename: thepantrybutler-com-me-api-openapi.yml
  format: yaml
  label: The Pantry Butler Me API
  slug: thepantrybutler-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-me-api-openapi.yml
- filename: thepantrybutler-com-pantry-api-openapi.yml
  format: yaml
  label: The Pantry Butler Pantry API
  slug: thepantrybutler-com-pantry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-pantry-api-openapi.yml
- filename: thepantrybutler-com-recipes-api-openapi.yml
  format: yaml
  label: The Pantry Butler Recipes API
  slug: thepantrybutler-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-recipes-api-openapi.yml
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
  domain: thepantrybutler.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 00:32:17 2027 GMT
  host: thepantrybutler.com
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
name: The Pantry Butler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Pantry Butler, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: The Pantry Butler
provider_slug: thepantrybutler-com
slug: thepantrybutler-com-domain-security
source_filename: thepantrybutler-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thepantrybutler.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 00:32:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thepantrybutler.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thepantrybutler-com/security/thepantrybutler-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Recipe App
- AI Kitchen Assistant
- Shopping list
- Cooking Creators
- Family Pantry
---
