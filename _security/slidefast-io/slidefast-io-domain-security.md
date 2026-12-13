---
api_specs:
- filename: slidefast-io-openapi-generated.yml
  format: yaml
  label: SlideFast API
  slug: slidefast-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidefast-io/openapi/_ae-authored/slidefast-io-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: slidefast.io
  spf: true
hosts:
- cert_expires: Jan 25 10:18:55 2027 GMT
  host: slidefast.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SlideFast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SlideFast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SlideFast
provider_slug: slidefast-io
slug: slidefast-io-domain-security
source_filename: slidefast-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slidefast.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:18:55 2027 GMT\n  hsts: false\ndomains:\n- domain: slidefast.io\n  dnssec: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slidefast-io/security/slidefast-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Marketing
- TikTok
- Automation
---
