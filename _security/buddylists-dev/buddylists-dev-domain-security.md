---
api_specs:
- filename: buddylists-dev-aup-api-openapi.yml
  format: yaml
  label: BuddyLists Aup API
  slug: buddylists-dev-aup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-aup-api-openapi.yml
- filename: buddylists-dev-business-days-api-openapi.yml
  format: yaml
  label: BuddyLists Business Days API
  slug: buddylists-dev-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-business-days-api-openapi.yml
- filename: buddylists-dev-mcp-api-openapi.yml
  format: yaml
  label: BuddyLists MCP API
  slug: buddylists-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-mcp-api-openapi.yml
- filename: buddylists-dev-org-api-openapi.yml
  format: yaml
  label: BuddyLists Org API
  slug: buddylists-dev-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-org-api-openapi.yml
- filename: buddylists-dev-presence-api-openapi.yml
  format: yaml
  label: BuddyLists Presence API
  slug: buddylists-dev-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-presence-api-openapi.yml
- filename: buddylists-dev-quest-api-openapi.yml
  format: yaml
  label: BuddyLists Quest API
  slug: buddylists-dev-quest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-quest-api-openapi.yml
- filename: buddylists-dev-receipt-api-openapi.yml
  format: yaml
  label: BuddyLists Receipt API
  slug: buddylists-dev-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-receipt-api-openapi.yml
- filename: buddylists-dev-roster-api-openapi.yml
  format: yaml
  label: BuddyLists Roster API
  slug: buddylists-dev-roster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-roster-api-openapi.yml
- filename: buddylists-dev-settlement-date-api-openapi.yml
  format: yaml
  label: BuddyLists Settlement Date API
  slug: buddylists-dev-settlement-date-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-settlement-date-api-openapi.yml
- filename: buddylists-dev-signal-api-openapi.yml
  format: yaml
  label: BuddyLists Signal API
  slug: buddylists-dev-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-signal-api-openapi.yml
- filename: buddylists-dev-submissions-api-openapi.yml
  format: yaml
  label: BuddyLists Submissions API
  slug: buddylists-dev-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-submissions-api-openapi.yml
- filename: buddylists-dev-suggest-api-openapi.yml
  format: yaml
  label: BuddyLists Suggest API
  slug: buddylists-dev-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-suggest-api-openapi.yml
- filename: buddylists-dev-waitlist-api-openapi.yml
  format: yaml
  label: BuddyLists Waitlist API
  slug: buddylists-dev-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buddylists-dev/openapi/buddylists-dev-waitlist-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buddylists.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 20:58:07 2027 GMT
  host: buddylists.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 20:58:57 2027 GMT
  host: www.buddylists.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BuddyLists Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuddyLists, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BuddyLists
provider_slug: buddylists-dev
slug: buddylists-dev-domain-security
source_filename: buddylists-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buddylists.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:58:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.buddylists.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:58:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buddylists.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buddylists-dev/security/buddylists-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Platform
- Agents
- Pilot
- Marketplace
---
