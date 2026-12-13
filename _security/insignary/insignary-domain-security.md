---
api_specs:
- filename: insignary-auth-api-openapi.yml
  format: yaml
  label: Insignary Auth API
  slug: insignary-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insignary/openapi/insignary-auth-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: insignary.com
  spf: true
hosts:
- cert_expires: Jan 18 03:52:49 2027 GMT
  host: insignary.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Insignary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Insignary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Insignary
provider_slug: insignary
slug: insignary-domain-security
source_filename: insignary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insignary.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 03:52:49 2027 GMT\n  hsts: false\ndomains:\n- domain: insignary.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insignary/security/insignary-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Software Composition Analysis
- Open Source
- SBOM
- Security
- Compliance
---
