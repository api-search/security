---
api_specs:
- filename: patentdata-ai-billing-api-openapi.yml
  format: yaml
  label: Patent Data Billing API
  slug: patentdata-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-billing-api-openapi.yml
- filename: patentdata-ai-meta-api-openapi.yml
  format: yaml
  label: Patent Data Meta API
  slug: patentdata-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-meta-api-openapi.yml
- filename: patentdata-ai-monitors-api-openapi.yml
  format: yaml
  label: Patent Data Monitors API
  slug: patentdata-ai-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-monitors-api-openapi.yml
- filename: patentdata-ai-patent-status-api-openapi.yml
  format: yaml
  label: Patent Data patent status API
  slug: patentdata-ai-patent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patentdata-ai/openapi/patentdata-ai-patent-status-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: patentdata.ai
  spf: true
hosts:
- cert_expires: Feb 10 18:34:00 2027 GMT
  host: patentdata.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patent Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patent Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Patent Data
provider_slug: patentdata-ai
slug: patentdata-ai-domain-security
source_filename: patentdata-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patentdata.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:34:00 2027 GMT\n  hsts: false\ndomains:\n- domain: patentdata.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/patentdata-ai/security/patentdata-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Patents
- Data
- Artificial Intelligence
- US
- Technology
---
