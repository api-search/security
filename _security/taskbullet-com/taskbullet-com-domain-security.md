---
api_specs:
- filename: taskbullet-com-actions-api-openapi.yml
  format: yaml
  label: taskbullet-com Actions API
  slug: taskbullet-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-actions-api-openapi.yml
- filename: taskbullet-com-balance-api-openapi.yml
  format: yaml
  label: taskbullet-com Balance API
  slug: taskbullet-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-balance-api-openapi.yml
- filename: taskbullet-com-delegate-api-openapi.yml
  format: yaml
  label: taskbullet-com Delegate API
  slug: taskbullet-com-delegate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-delegate-api-openapi.yml
- filename: taskbullet-com-tasks-api-openapi.yml
  format: yaml
  label: taskbullet-com Tasks API
  slug: taskbullet-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-tasks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dnssec: true
  domain: taskbullet.com
  spf: true
hosts:
- cert_expires: Jan  1 18:24:28 2027 GMT
  host: taskbullet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: taskbullet-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for taskbullet-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: taskbullet-com
provider_slug: taskbullet-com
slug: taskbullet-com-domain-security
source_filename: taskbullet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskbullet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 18:24:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: taskbullet.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/taskbullet-com/security/taskbullet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Virtual Assistant
- Software-as-a-Service
- US Business
- Productivity
---
