---
api_specs:
- filename: statuser-cloud-openapi-generated.yml
  format: yaml
  label: Statuser API
  slug: statuser-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statuser-cloud/openapi/_ae-authored/statuser-cloud-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: statuser.cloud
  spf: true
hosts:
- cert_expires: Jan  7 10:29:24 2027 GMT
  host: statuser.cloud
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Statuser Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statuser, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Statuser
provider_slug: statuser-cloud
slug: statuser-cloud-domain-security
source_filename: statuser-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statuser.cloud\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  7 10:29:24 2027 GMT\n  hsts: false\ndomains:\n- domain: statuser.cloud\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statuser-cloud/security/statuser-cloud-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Company
- Monitoring
- Uptime
- Alerts
- Software-as-a-Service
---
