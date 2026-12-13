---
api_specs:
- filename: starsphera-com-a2a-api-openapi.yml
  format: yaml
  label: Sphere A2a API
  slug: starsphera-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-a2a-api-openapi.yml
- filename: starsphera-com-felix-api-openapi.yml
  format: yaml
  label: Sphere Felix API
  slug: starsphera-com-felix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-felix-api-openapi.yml
- filename: starsphera-com-health-api-openapi.yml
  format: yaml
  label: Sphere Health API
  slug: starsphera-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-health-api-openapi.yml
- filename: starsphera-com-marketplace-api-openapi.yml
  format: yaml
  label: Sphere Marketplace API
  slug: starsphera-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-marketplace-api-openapi.yml
- filename: starsphera-com-provider-api-openapi.yml
  format: yaml
  label: Sphere Provider API
  slug: starsphera-com-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-provider-api-openapi.yml
- filename: starsphera-com-sphere-agent-marketplace-api-openapi.yml
  format: yaml
  label: Sphere Sphere Agent Marketplace API
  slug: starsphera-com-sphere-agent-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-sphere-agent-marketplace-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: starsphera.com
  spf: true
hosts:
- cert_expires: Jan 29 05:14:59 2027 GMT
  host: starsphera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sphere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sphere, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sphere
provider_slug: starsphera-com
slug: starsphera-com-domain-security
source_filename: starsphera-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: starsphera.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 05:14:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: starsphera.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/starsphera-com/security/starsphera-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Assistant
- Marketplace
- AI Agents
- Personal Assistant
---
