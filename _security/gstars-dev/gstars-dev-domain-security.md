---
api_specs:
- filename: gstars-dev-categories-api-openapi.yml
  format: yaml
  label: GStars Categories API
  slug: gstars-dev-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-categories-api-openapi.yml
- filename: gstars-dev-repo-api-openapi.yml
  format: yaml
  label: GStars Repo API
  slug: gstars-dev-repo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-repo-api-openapi.yml
- filename: gstars-dev-repositories-api-openapi.yml
  format: yaml
  label: GStars Repositories API
  slug: gstars-dev-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-repositories-api-openapi.yml
- filename: gstars-dev-trending-api-openapi.yml
  format: yaml
  label: GStars Trending API
  slug: gstars-dev-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstars-dev/openapi/gstars-dev-trending-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gstars.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 18:09:35 2027 GMT
  host: gstars.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GStars Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GStars, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GStars
provider_slug: gstars-dev
slug: gstars-dev-domain-security
source_filename: gstars-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gstars.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:09:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gstars.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gstars-dev/security/gstars-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GitHub
- Analytics
- Open Source
- Trends
---
