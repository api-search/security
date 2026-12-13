---
api_specs:
- filename: snapsweep-dev-signup-api-openapi.yml
  format: yaml
  label: SnapSweep Signup API
  slug: snapsweep-dev-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapsweep-dev/openapi/snapsweep-dev-signup-api-openapi.yml
- filename: snapsweep-dev-verify-api-openapi.yml
  format: yaml
  label: SnapSweep Verify API
  slug: snapsweep-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapsweep-dev/openapi/snapsweep-dev-verify-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:hello@snapsweep.dev"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: snapsweep.dev
  spf: true
hosts:
- cert_expires: Dec 29 02:19:38 2026 GMT
  host: snapsweep.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SnapSweep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnapSweep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SnapSweep
provider_slug: snapsweep-dev
slug: snapsweep-dev-domain-security
source_filename: snapsweep-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snapsweep.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 02:19:38 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: snapsweep.dev\n  dnssec: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:hello@snapsweep.dev\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapsweep-dev/security/snapsweep-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Browser
- Monitoring
- Real-World
---
