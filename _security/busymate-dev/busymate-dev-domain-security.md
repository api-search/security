---
api_specs:
- filename: busymate-dev-core-openapi-generated.yml
  format: yaml
  label: Busymate DevTools core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/busymate-dev/openapi/_ae-authored/busymate-dev-core-openapi-generated.yml
- filename: busymate-dev-federation-openapi-generated.yml
  format: yaml
  label: Busymate DevTools federation API
  slug: federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/busymate-dev/openapi/_ae-authored/busymate-dev-federation-openapi-generated.yml
- filename: busymate-dev-mcp-openapi-generated.yml
  format: yaml
  label: Busymate DevTools mcp API
  slug: mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/busymate-dev/openapi/_ae-authored/busymate-dev-mcp-openapi-generated.yml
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
  domain: busymate.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: busymate.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 10:23:21 2027 GMT
  host: busymate.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 10:23:21 2027 GMT
  host: docs.busymate.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 10:23:21 2027 GMT
  host: api.busymate.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Busymate DevTools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Busymate DevTools, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Busymate DevTools
provider_slug: busymate-dev
slug: busymate-dev-domain-security
source_filename: busymate-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: busymate.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 10:23:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.busymate.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 10:23:21 2027 GMT\n  hsts: false\n- host: api.busymate.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 10:23:21 2027 GMT\n  hsts: null\ndomains:\n- domain: busymate.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: busymate.net\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/busymate-dev/security/busymate-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Developer Tools
- Network Monitoring
- HTTPS Debugging
- AI Assistance
- Mobile Development
---
