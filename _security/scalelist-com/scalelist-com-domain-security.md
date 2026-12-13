---
api_specs:
- filename: scalelist-com-agent-api-openapi.yml
  format: yaml
  label: Scalelist Agent API
  slug: scalelist-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-agent-api-openapi.yml
- filename: scalelist-com-zeroclick-api-openapi.yml
  format: yaml
  label: Scalelist Zeroclick API
  slug: scalelist-com-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-zeroclick-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scalelist.com
  spf: true
hosts:
- cert_expires: Jan 24 10:39:44 2027 GMT
  host: scalelist.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scalelist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scalelist, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Scalelist
provider_slug: scalelist-com
slug: scalelist-com-domain-security
source_filename: scalelist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scalelist.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:39:44 2027 GMT\n  hsts: false\ndomains:\n- domain: scalelist.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scalelist-com/security/scalelist-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Lead Generation
- Artificial Intelligence
- B2B Data
- Email Verification
- Software-as-a-Service
---
