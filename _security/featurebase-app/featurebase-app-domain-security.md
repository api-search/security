---
api_specs:
- filename: featurebase-app-openapi-generated.yml
  format: yaml
  label: Featurebase API
  slug: featurebase-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featurebase-app/openapi/_ae-authored/featurebase-app-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: featurebase.app
  spf: true
hosts:
- cert_expires: Jan 19 00:50:58 2027 GMT
  host: www.featurebase.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Featurebase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Featurebase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Featurebase
provider_slug: featurebase-app
slug: featurebase-app-domain-security
source_filename: featurebase-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.featurebase.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:50:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: featurebase.app\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/featurebase-app/security/featurebase-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Feedback
- Customer Service
- Help Desk
- Changelog
- Roadmaps
- MCP
- Webhook
- AI Agents
---
