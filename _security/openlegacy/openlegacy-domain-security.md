---
api_specs:
- filename: openlegacy-openapi-generated.yml
  format: yaml
  label: OpenLegacy API
  slug: openlegacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegacy/openapi/_ae-authored/openlegacy-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: openlegacy.com
  spf: true
hosts:
- cert_expires: Jun  9 09:58:28 2027 GMT
  host: www.openlegacy.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenLegacy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenLegacy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenLegacy
provider_slug: openlegacy
slug: openlegacy-domain-security
source_filename: openlegacy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openlegacy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 09:58:28 2027 GMT\n  hsts: false\ndomains:\n- domain: openlegacy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openlegacy/security/openlegacy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Mainframe Modernization
- AI‑Ready Services
- Legacy Integration
- Enterprise Software
---
