---
description: ''
domains:
- caa:
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: speira.com
  spf: true
hosts:
- cert_expires: Jan 21 06:56:34 2027 GMT
  host: speira.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Speira Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speira, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Speira
provider_slug: speira
slug: speira-domain-security
source_filename: speira-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speira.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 06:56:34 2027 GMT\n  hsts: false\ndomains:\n- domain: speira.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speira/security/speira-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Aluminium
- Recycling
- Manufacturing
- Sustainability
- Germany
---
