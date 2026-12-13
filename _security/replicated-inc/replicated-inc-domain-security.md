---
api_specs:
- filename: replicated-inc-openapi-generated.yml
  format: yaml
  label: Replicated, Inc. API
  slug: replicated-inc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicated-inc/openapi/_ae-authored/replicated-inc-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: replicated.com
  spf: true
hosts:
- cert_expires: Jan 25 09:17:10 2027 GMT
  host: www.replicated.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Replicated, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Replicated, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Replicated, Inc.
provider_slug: replicated-inc
slug: replicated-inc-domain-security
source_filename: replicated-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.replicated.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 09:17:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: replicated.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/replicated-inc/security/replicated-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Self-Hosting
- Enterprise
- Software Distribution
- DevOps
- Cloud-Native
---
