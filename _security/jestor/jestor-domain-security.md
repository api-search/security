---
api_specs:
- filename: jestor-object-api-openapi.yml
  format: yaml
  label: Jestor Object API
  slug: jestor-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-object-api-openapi.yml
- filename: jestor-org-api-openapi.yml
  format: yaml
  label: Jestor Org API
  slug: jestor-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-org-api-openapi.yml
- filename: jestor-uploads-api-openapi.yml
  format: yaml
  label: Jestor Uploads API
  slug: jestor-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-uploads-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: jestor.com
  spf: true
hosts:
- cert_expires: Feb 22 07:21:12 2027 GMT
  host: jestor.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jestor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jestor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jestor
provider_slug: jestor
slug: jestor-domain-security
source_filename: jestor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jestor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:21:12 2027 GMT\n  hsts: false\ndomains:\n- domain: jestor.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jestor/security/jestor-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- ERP Integration
- Workflow Automation
- AI Agents
- Custom Apps
- Business Operations
---
