---
api_specs:
- filename: humanitycommons-org-health-api-openapi.yml
  format: yaml
  label: Humanity Commons Health API
  slug: humanitycommons-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-health-api-openapi.yml
- filename: humanitycommons-org-mcp-api-openapi.yml
  format: yaml
  label: Humanity Commons MCP API
  slug: humanitycommons-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-mcp-api-openapi.yml
- filename: humanitycommons-org-peers-api-openapi.yml
  format: yaml
  label: Humanity Commons Peers API
  slug: humanitycommons-org-peers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-peers-api-openapi.yml
- filename: humanitycommons-org-records-api-openapi.yml
  format: yaml
  label: Humanity Commons Records API
  slug: humanitycommons-org-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-records-api-openapi.yml
- filename: humanitycommons-org-well-known-api-openapi.yml
  format: yaml
  label: Humanity Commons .well Known API
  slug: humanitycommons-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanitycommons-org/openapi/humanitycommons-org-well-known-api-openapi.yml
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
  domain: humanitycommons.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 04:46:36 2027 GMT
  host: humanitycommons.org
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
name: Humanity Commons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humanity Commons, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Humanity Commons
provider_slug: humanitycommons-org
slug: humanitycommons-org-domain-security
source_filename: humanitycommons-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humanitycommons.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:46:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: humanitycommons.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humanitycommons-org/security/humanitycommons-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Knowledge
- Open Source
- Federation
- Artificial Intelligence
- Community
---
