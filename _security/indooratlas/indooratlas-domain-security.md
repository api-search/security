---
api_specs:
- filename: indooratlas-openapi-generated.yml
  format: yaml
  label: IndoorAtlas API
  slug: indooratlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indooratlas/openapi/_ae-authored/indooratlas-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: indooratlas.com
  spf: true
hosts:
- cert_expires: Feb 14 07:33:34 2027 GMT
  host: www.indooratlas.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IndoorAtlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IndoorAtlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IndoorAtlas
provider_slug: indooratlas
slug: indooratlas-domain-security
source_filename: indooratlas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indooratlas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:33:34 2027 GMT\n  hsts: false\ndomains:\n- domain: indooratlas.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indooratlas/security/indooratlas-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Indoor
- Positioning
- SDK
- Mapping
- IoT
---
