---
api_specs:
- filename: emplifi-openapi-generated.yml
  format: yaml
  label: Emplifi API
  slug: emplifi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emplifi/openapi/_ae-authored/emplifi-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: emplifi.io
  spf: true
hosts:
- cert_expires: Jan 24 02:10:15 2027 GMT
  host: emplifi.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Emplifi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emplifi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Emplifi
provider_slug: emplifi
slug: emplifi-domain-security
source_filename: emplifi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emplifi.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 02:10:15 2027 GMT\n  hsts: false\ndomains:\n- domain: emplifi.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emplifi/security/emplifi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Social Media
- Customer Experience
- Artificial Intelligence
- Marketing
---
