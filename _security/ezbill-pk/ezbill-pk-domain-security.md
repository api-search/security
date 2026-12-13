---
api_specs:
- filename: ezbill-pk-openapi-generated.yml
  format: yaml
  label: EZBILL API
  slug: ezbill-pk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezbill-pk/openapi/_ae-authored/ezbill-pk-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: ezbill.pk
  spf: true
hosts:
- cert_expires: Feb 13 12:26:34 2027 GMT
  host: ezbill.pk
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EZBILL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EZBILL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EZBILL
provider_slug: ezbill-pk
slug: ezbill-pk-domain-security
source_filename: ezbill-pk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ezbill.pk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:26:34 2027 GMT\n  hsts: false\ndomains:\n- domain: ezbill.pk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ezbill-pk/security/ezbill-pk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Pakistan
- Fintech
- EZBILL
---
