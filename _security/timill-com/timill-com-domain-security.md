---
api_specs:
- filename: timill-com-openapi-generated.yml
  format: yaml
  label: Timill API
  slug: timill-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timill-com/openapi/_ae-authored/timill-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: timill.com
  spf: true
hosts:
- cert_expires: Feb 21 02:23:01 2027 GMT
  host: timill.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Timill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Timill, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Timill
provider_slug: timill-com
slug: timill-com-domain-security
source_filename: timill-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timill.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:23:01 2027 GMT\n  hsts: false\ndomains:\n- domain: timill.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timill-com/security/timill-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Work Management
- Manufacturing
- Field Service Management
- Engineering
- Professional Services
---
