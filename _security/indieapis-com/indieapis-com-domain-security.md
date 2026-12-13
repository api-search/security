---
api_specs:
- filename: indieapis-com-openapi-generated.yml
  format: yaml
  label: IndieAPIs API
  slug: indieapis-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indieapis-com/openapi/_ae-authored/indieapis-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: indieapis.com
  spf: true
hosts:
- cert_expires: Mar  1 08:43:42 2027 GMT
  host: indieapis.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IndieAPIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IndieAPIs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IndieAPIs
provider_slug: indieapis-com
slug: indieapis-com-domain-security
source_filename: indieapis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: indieapis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:43:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: indieapis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indieapis-com/security/indieapis-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Developer Tools
- Artificial Intelligence
---
