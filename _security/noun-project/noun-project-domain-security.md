---
api_specs:
- filename: noun-project-autocomplete-api-openapi.yml
  format: yaml
  label: Noun Project Autocomplete API
  slug: noun-project-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noun-project/openapi/noun-project-autocomplete-api-openapi.yml
- filename: noun-project-blocklist-api-openapi.yml
  format: yaml
  label: Noun Project Blocklist API
  slug: noun-project-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noun-project/openapi/noun-project-blocklist-api-openapi.yml
- filename: noun-project-collection-api-openapi.yml
  format: yaml
  label: Noun Project Collection API
  slug: noun-project-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noun-project/openapi/noun-project-collection-api-openapi.yml
- filename: noun-project-icon-api-openapi.yml
  format: yaml
  label: Noun Project Icon API
  slug: noun-project-icon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noun-project/openapi/noun-project-icon-api-openapi.yml
- filename: noun-project-usage-api-openapi.yml
  format: yaml
  label: Noun Project Usage API
  slug: noun-project-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noun-project/openapi/noun-project-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thenounproject.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: thenounproject.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.thenounproject.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Noun Project Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Noun Project, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Noun Project
provider_slug: noun-project
slug: noun-project-domain-security
source_filename: noun-project-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thenounproject.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\n- host: api.thenounproject.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: thenounproject.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/noun-project/security/noun-project-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Icons
- SVG
- Visual Language
- Design Assets
- Public APIs
- Design
---
