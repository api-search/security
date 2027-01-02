---
api_specs:
- filename: automo-build-agent-api-openapi.yml
  format: yaml
  label: Automo Agent API
  slug: automo-build-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-api-openapi.yml
- filename: automo-build-mcp-api-openapi.yml
  format: yaml
  label: Automo MCP API
  slug: automo-build-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-mcp-api-openapi.yml
- filename: automo-build-oauth-api-openapi.yml
  format: yaml
  label: Automo OAuth API
  slug: automo-build-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-oauth-api-openapi.yml
- filename: automo-build-openapi-json-api-openapi.yml
  format: yaml
  label: Automo Openapi.json API
  slug: automo-build-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-openapi-json-api-openapi.yml
- filename: automo-build-well-known-api-openapi.yml
  format: yaml
  label: Automo .well Known API
  slug: automo-build-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-well-known-api-openapi.yml
- filename: automo-build-agent-access-pilot-api-openapi.yml
  format: yaml
  label: Automo Agent Access pilot API
  slug: automo-build-agent-access-pilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-access-pilot-api-openapi.yml
- filename: automo-build-agent-health-free-api-openapi.yml
  format: yaml
  label: Automo Agent health (free) API
  slug: automo-build-agent-health-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-health-free-api-openapi.yml
- filename: automo-build-health-api-openapi.yml
  format: yaml
  label: Automo Health API
  slug: automo-build-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-health-api-openapi.yml
- filename: automo-build-ip-api-openapi.yml
  format: yaml
  label: Automo Ip API
  slug: automo-build-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-ip-api-openapi.yml
- filename: automo-build-keys-api-openapi.yml
  format: yaml
  label: Automo Keys API
  slug: automo-build-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-keys-api-openapi.yml
- filename: automo-build-probe-me-api-openapi.yml
  format: yaml
  label: Automo Probe Me API
  slug: automo-build-probe-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-probe-me-api-openapi.yml
- filename: automo-build-trace-api-openapi.yml
  format: yaml
  label: Automo Trace API
  slug: automo-build-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-trace-api-openapi.yml
- filename: automo-build-usage-api-openapi.yml
  format: yaml
  label: Automo Usage API
  slug: automo-build-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-usage-api-openapi.yml
- filename: automo-build-utils-api-openapi.yml
  format: yaml
  label: Automo Utils API
  slug: automo-build-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-utils-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: automo.build
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autonet.work
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 17:46:14 2027 GMT
  host: automo.build
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 10:36:43 2027 GMT
  host: mcp.automo.build
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 08:32:28 2027 GMT
  host: autonet.work
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Automo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Automo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Automo
provider_slug: automo-build
slug: automo-build-domain-security
source_filename: automo-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: automo.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:46:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.automo.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:36:43 2027 GMT\n  hsts: null\n- host: autonet.work\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:32:28 2027 GMT\n  hsts: false\ndomains:\n- domain: automo.build\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n \
  \ txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: autonet.work\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/automo-build/security/automo-build-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Platform
- Low-Code
- Automation
- Software Development
---
