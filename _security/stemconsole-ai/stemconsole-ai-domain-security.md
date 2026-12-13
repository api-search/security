---
api_specs:
- filename: stemconsole-ai-batches-api-openapi.yml
  format: yaml
  label: StemConsole Batches API
  slug: stemconsole-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-batches-api-openapi.yml
- filename: stemconsole-ai-health-api-openapi.yml
  format: yaml
  label: StemConsole Health API
  slug: stemconsole-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-health-api-openapi.yml
- filename: stemconsole-ai-me-api-openapi.yml
  format: yaml
  label: StemConsole Me API
  slug: stemconsole-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-me-api-openapi.yml
- filename: stemconsole-ai-setlists-api-openapi.yml
  format: yaml
  label: StemConsole Setlists API
  slug: stemconsole-ai-setlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-setlists-api-openapi.yml
- filename: stemconsole-ai-splits-api-openapi.yml
  format: yaml
  label: StemConsole Splits API
  slug: stemconsole-ai-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-splits-api-openapi.yml
- filename: stemconsole-ai-uploads-api-openapi.yml
  format: yaml
  label: StemConsole Uploads API
  slug: stemconsole-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-uploads-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: stemconsole.ai
  spf: true
hosts:
- cert_expires: Jan 12 00:39:48 2027 GMT
  host: stemconsole.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StemConsole Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StemConsole, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: StemConsole
provider_slug: stemconsole-ai
slug: stemconsole-ai-domain-security
source_filename: stemconsole-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stemconsole.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 00:39:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stemconsole.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stemconsole-ai/security/stemconsole-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Audio
- Artificial Intelligence
- Music
- Stem Splitting
- Web App
---
