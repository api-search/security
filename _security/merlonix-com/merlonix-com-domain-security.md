---
api_specs:
- filename: merlonix-com-alerts-api-openapi.yml
  format: yaml
  label: Merlonix Alerts API
  slug: merlonix-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merlonix-com/openapi/merlonix-com-alerts-api-openapi.yml
- filename: merlonix-com-assets-api-openapi.yml
  format: yaml
  label: Merlonix Assets API
  slug: merlonix-com-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merlonix-com/openapi/merlonix-com-assets-api-openapi.yml
- filename: merlonix-com-channels-api-openapi.yml
  format: yaml
  label: Merlonix Channels API
  slug: merlonix-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merlonix-com/openapi/merlonix-com-channels-api-openapi.yml
- filename: merlonix-com-checks-api-openapi.yml
  format: yaml
  label: Merlonix Checks API
  slug: merlonix-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merlonix-com/openapi/merlonix-com-checks-api-openapi.yml
- filename: merlonix-com-clients-api-openapi.yml
  format: yaml
  label: Merlonix Clients API
  slug: merlonix-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merlonix-com/openapi/merlonix-com-clients-api-openapi.yml
- filename: merlonix-com-status-pages-api-openapi.yml
  format: yaml
  label: Merlonix Status pages API
  slug: merlonix-com-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merlonix-com/openapi/merlonix-com-status-pages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: merlonix.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 08:33:42 2027 GMT
  host: merlonix.com
  hsts: null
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
- cert_expires: Feb 14 01:39:17 2027 GMT
  host: api.merlonix.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Merlonix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Merlonix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Merlonix
provider_slug: merlonix-com
slug: merlonix-com-domain-security
source_filename: merlonix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: merlonix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:33:42 2027 GMT\n  hsts: null\n- host: api.merlonix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:39:17 2027 GMT\n  hsts: null\ndomains:\n- domain: merlonix.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/merlonix-com/security/merlonix-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Monitoring
- Uptime
- TLS
- DNS
- Alerting
- AI Triage
- Agency Tools
---
