---
api_specs:
- filename: teas-co-uk-anchor-api-openapi.yml
  format: yaml
  label: Teas.co.uk Anchor API
  slug: teas-co-uk-anchor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-anchor-api-openapi.yml
- filename: teas-co-uk-discovery-api-openapi.yml
  format: yaml
  label: Teas.co.uk Discovery API
  slug: teas-co-uk-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-discovery-api-openapi.yml
- filename: teas-co-uk-mcp-api-openapi.yml
  format: yaml
  label: Teas.co.uk MCP API
  slug: teas-co-uk-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-mcp-api-openapi.yml
- filename: teas-co-uk-media-api-openapi.yml
  format: yaml
  label: Teas.co.uk Media API
  slug: teas-co-uk-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-media-api-openapi.yml
- filename: teas-co-uk-narrative-api-openapi.yml
  format: yaml
  label: Teas.co.uk Narrative API
  slug: teas-co-uk-narrative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-narrative-api-openapi.yml
- filename: teas-co-uk-sitemap-api-openapi.yml
  format: yaml
  label: Teas.co.uk Sitemap API
  slug: teas-co-uk-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-sitemap-api-openapi.yml
- filename: teas-co-uk-structured-api-openapi.yml
  format: yaml
  label: Teas.co.uk Structured API
  slug: teas-co-uk-structured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-structured-api-openapi.yml
- filename: teas-co-uk-under-the-hood-api-openapi.yml
  format: yaml
  label: Teas.co.uk Under The Hood API
  slug: teas-co-uk-under-the-hood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teas-co-uk/openapi/teas-co-uk-under-the-hood-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: teas.co.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 17:02:44 2027 GMT
  host: teas.co.uk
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
name: Teas.co.uk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teas.co.uk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Teas.co.uk
provider_slug: teas-co-uk
slug: teas-co-uk-domain-security
source_filename: teas-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teas.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:02:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: teas.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teas-co-uk/security/teas-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Tea
- British Tea
- Gift Cards
- Rewards
- Recipes
---
