---
api_specs:
- filename: invintory-openapi-generated.yml
  format: yaml
  label: InVintory API
  slug: invintory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invintory/openapi/_ae-authored/invintory-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: true
  domain: invintory.com
  spf: true
hosts:
- cert_expires: Mar  4 17:15:39 2027 GMT
  host: invintory.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: InVintory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InVintory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: InVintory
provider_slug: invintory
slug: invintory-domain-security
source_filename: invintory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: invintory.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:15:39 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: invintory.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invintory/security/invintory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Wine
- Cellar
- Inventory
- App
- Collectors
---
