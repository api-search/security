---
api_specs:
- filename: mcpfax-de-balance-api-openapi.yml
  format: yaml
  label: mcpfax Balance API
  slug: mcpfax-de-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-balance-api-openapi.yml
- filename: mcpfax-de-contacts-api-openapi.yml
  format: yaml
  label: mcpfax Contacts API
  slug: mcpfax-de-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-contacts-api-openapi.yml
- filename: mcpfax-de-fax-api-openapi.yml
  format: yaml
  label: mcpfax Fax API
  slug: mcpfax-de-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-fax-api-openapi.yml
- filename: mcpfax-de-faxes-api-openapi.yml
  format: yaml
  label: mcpfax Faxes API
  slug: mcpfax-de-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-faxes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mcpfax.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 04:43:43 2027 GMT
  host: mcpfax.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: mcpfax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mcpfax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: mcpfax
provider_slug: mcpfax-de
slug: mcpfax-de-domain-security
source_filename: mcpfax-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mcpfax.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 04:43:43 2027 GMT\n  hsts: false\ndomains:\n- domain: mcpfax.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mcpfax-de/security/mcpfax-de-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fax
- Online Fax
- MCP
- Messaging
- Communications
- Austria
---
