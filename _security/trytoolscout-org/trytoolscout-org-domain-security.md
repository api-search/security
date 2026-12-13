---
api_specs:
- filename: trytoolscout-org-distribution-api-openapi.yml
  format: yaml
  label: ToolScout Distribution API
  slug: trytoolscout-org-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-distribution-api-openapi.yml
- filename: trytoolscout-org-embed-api-openapi.yml
  format: yaml
  label: ToolScout Embed API
  slug: trytoolscout-org-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-embed-api-openapi.yml
- filename: trytoolscout-org-recommend-api-openapi.yml
  format: yaml
  label: ToolScout Recommend API
  slug: trytoolscout-org-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-recommend-api-openapi.yml
- filename: trytoolscout-org-well-known-api-openapi.yml
  format: yaml
  label: ToolScout .well Known API
  slug: trytoolscout-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-well-known-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: trytoolscout.org
  spf: true
hosts:
- cert_expires: Jan 25 21:29:53 2027 GMT
  host: trytoolscout.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToolScout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolScout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ToolScout
provider_slug: trytoolscout-org
slug: trytoolscout-org-domain-security
source_filename: trytoolscout-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trytoolscout.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:29:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trytoolscout.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trytoolscout-org/security/trytoolscout-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software
- Recommendations
- Comparison
- Software-as-a-Service
- Open Source
---
