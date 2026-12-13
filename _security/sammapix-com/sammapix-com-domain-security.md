---
api_specs:
- filename: sammapix-com-health-api-openapi.yml
  format: yaml
  label: SammaPix Health API
  slug: sammapix-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sammapix-com/openapi/sammapix-com-health-api-openapi.yml
- filename: sammapix-com-pipeline-api-openapi.yml
  format: yaml
  label: SammaPix Pipeline API
  slug: sammapix-com-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sammapix-com/openapi/sammapix-com-pipeline-api-openapi.yml
- filename: sammapix-com-sammapix-api-image-pdf-processing-for-ai-agents-api-openapi.yml
  format: yaml
  label: SammaPix SammaPix API — Image & PDF Processing For AI Agents API
  slug: sammapix-com-sammapix-api-image-pdf-processing-for-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sammapix-com/openapi/sammapix-com-sammapix-api-image-pdf-processing-for-ai-agents-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: sammapix.com
  spf: true
hosts:
- cert_expires: Feb  1 16:47:31 2027 GMT
  host: sammapix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SammaPix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SammaPix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SammaPix
provider_slug: sammapix-com
slug: sammapix-com-domain-security
source_filename: sammapix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sammapix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:47:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sammapix.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sammapix-com/security/sammapix-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Photos
- Artificial Intelligence
- Image Processing
- OpenAPI
---
