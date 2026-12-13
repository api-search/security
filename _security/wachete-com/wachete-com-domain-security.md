---
api_specs:
- filename: wachete-com-data-api-openapi.yml
  format: yaml
  label: Wachete Data API
  slug: wachete-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wachete-com/openapi/wachete-com-data-api-openapi.yml
- filename: wachete-com-folder-api-openapi.yml
  format: yaml
  label: Wachete Folder API
  slug: wachete-com-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wachete-com/openapi/wachete-com-folder-api-openapi.yml
- filename: wachete-com-notification-api-openapi.yml
  format: yaml
  label: Wachete Notification API
  slug: wachete-com-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wachete-com/openapi/wachete-com-notification-api-openapi.yml
- filename: wachete-com-task-api-openapi.yml
  format: yaml
  label: Wachete Task API
  slug: wachete-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wachete-com/openapi/wachete-com-task-api-openapi.yml
- filename: wachete-com-user-api-openapi.yml
  format: yaml
  label: Wachete User API
  slug: wachete-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wachete-com/openapi/wachete-com-user-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wachete.com
  spf: true
hosts:
- cert_expires: Jan 24 22:05:12 2027 GMT
  host: wachete.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wachete Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wachete, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wachete
provider_slug: wachete-com
slug: wachete-com-domain-security
source_filename: wachete-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wachete.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:05:12 2027 GMT\n  hsts: false\ndomains:\n- domain: wachete.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wachete-com/security/wachete-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Monitoring
- Change Detection
- Competitor Monitoring
---
