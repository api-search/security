---
api_specs:
- filename: docs
  format: yaml
  label: Craft.io Workspace API
  slug: craftio-workspace-api
  spec_type: OpenAPI
  url: https://api.craft.io/docs
- filename: docs
  format: yaml
  label: Craft.io Portfolio API
  slug: craftio-portfolio-api
  spec_type: OpenAPI
  url: https://api.craft.io/docs
- filename: docs
  format: yaml
  label: Craft.io Feedback Portal API
  slug: craftio-feedback-portal-api
  spec_type: OpenAPI
  url: https://api.craft.io/docs
- filename: craft-io-feedback-items-api-openapi.yml
  format: yaml
  label: Craft.io Feedback items API
  slug: craft-io-feedback-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-feedback-items-api-openapi.yml
- filename: craft-io-feedback-portals-api-openapi.yml
  format: yaml
  label: Craft.io Feedback Portals API
  slug: craft-io-feedback-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-feedback-portals-api-openapi.yml
- filename: craft-io-introspection-api-openapi.yml
  format: yaml
  label: Craft.io Introspection API
  slug: craft-io-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-introspection-api-openapi.yml
- filename: craft-io-portfolios-api-openapi.yml
  format: yaml
  label: Craft.io Portfolios API
  slug: craft-io-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-portfolios-api-openapi.yml
- filename: craft-io-work-items-and-okrs-api-openapi.yml
  format: yaml
  label: Craft.io Work Items and OKRs API
  slug: craft-io-work-items-and-okrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-work-items-and-okrs-api-openapi.yml
- filename: craft-io-workspaces-api-openapi.yml
  format: yaml
  label: Craft.io Workspaces API
  slug: craft-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-workspaces-api-openapi.yml
- filename: craft-io-views-api-openapi.yml
  format: yaml
  label: Craft.io Views API
  slug: craft-io-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft-io/openapi/craft-io-views-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "awstrust.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: craft.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 12 03:25:03 2027 GMT
  host: craft.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 02:58:22 2027 GMT
  host: help.craft.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 02:58:22 2027 GMT
  host: api.craft.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Craft.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Craft.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Craft.io
provider_slug: craft-io
slug: craft-io-domain-security
source_filename: craft-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craft.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:25:03 2027 GMT\n  hsts: false\n- host: help.craft.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:58:22 2027 GMT\n  hsts: false\n- host: api.craft.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:58:22 2027 GMT\n  hsts: null\ndomains:\n- domain: craft.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craft-io/security/craft-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Product Management
- Roadmaps
- OKRs
- Backlog
- Feedback
- Portfolio
- Specification
---
