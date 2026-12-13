---
api_specs:
- filename: xitoring-com-core-openapi-generated.yml
  format: yaml
  label: Xitoring core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-core-openapi-generated.yml
- filename: xitoring-com-incidents-openapi-generated.yml
  format: yaml
  label: Xitoring Incidents API
  slug: incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-incidents-openapi-generated.yml
- filename: xitoring-com-on-call-openapi-generated.yml
  format: yaml
  label: Xitoring On-Call API
  slug: on-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-on-call-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: xitoring.com
  spf: true
hosts:
- cert_expires: Jan  8 17:30:05 2027 GMT
  host: xitoring.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xitoring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xitoring, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Xitoring
provider_slug: xitoring-com
slug: xitoring-com-domain-security
source_filename: xitoring-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xitoring.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 17:30:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xitoring.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xitoring-com/security/xitoring-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Monitoring
- DevOps
- Software-as-a-Service
- Infrastructure
- Uptime
- Company
---
