---
api_specs:
- filename: signsimple-app-agentdocuments-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Documents API
  slug: signsimple-app-agentdocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentdocuments-api-openapi.yml
- filename: signsimple-app-agentsend-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Send API
  slug: signsimple-app-agentsend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentsend-api-openapi.yml
- filename: signsimple-app-agentstatus-api-openapi.yml
  format: yaml
  label: Sign Simple Agent Status API
  slug: signsimple-app-agentstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsimple-app/openapi/signsimple-app-agentstatus-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: signsimple.app
  spf: false
hosts:
- cert_expires: Jan  4 23:46:47 2027 GMT
  host: signsimple.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sign Simple Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sign Simple, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Sign Simple
provider_slug: signsimple-app
slug: signsimple-app-domain-security
source_filename: signsimple-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signsimple.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:46:47 2027 GMT\n  hsts: false\ndomains:\n- domain: signsimple.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signsimple-app/security/signsimple-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Signature
- Free
- Software-as-a-Service
- Document Management
---
