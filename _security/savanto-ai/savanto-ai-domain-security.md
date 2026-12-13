---
api_specs:
- filename: savanto-ai-api-openapi.json
  format: json
  label: Savanto API API
  slug: savanto-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savanto-ai/openapi/_original/savanto-ai-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: savanto.ai
  spf: true
hosts:
- cert_expires: Apr 16 05:24:27 2027 GMT
  host: savanto.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Savanto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Savanto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Savanto
provider_slug: savanto-ai
slug: savanto-ai-domain-security
source_filename: savanto-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: savanto.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 05:24:27 2027 GMT\n  hsts: false\ndomains:\n- domain: savanto.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/savanto-ai/security/savanto-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Engineering
- Enterprise
- Automation
- Software-as-a-Service
---
