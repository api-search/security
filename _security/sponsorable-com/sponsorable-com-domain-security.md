---
api_specs:
- filename: sponsorable-com-openapi-generated.yml
  format: yaml
  label: Sponsorable API
  slug: sponsorable-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponsorable-com/openapi/_ae-authored/sponsorable-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sponsorable.com
  spf: true
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: sponsorable.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sponsorable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sponsorable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sponsorable
provider_slug: sponsorable-com
slug: sponsorable-com-domain-security
source_filename: sponsorable-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sponsorable.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sponsorable.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sponsorable-com/security/sponsorable-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Podcasts
- Sponsorship
- Marketing
- Database
---
