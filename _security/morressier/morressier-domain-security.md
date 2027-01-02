---
api_specs:
- filename: morressier-discussionservice-api-openapi.yml
  format: yaml
  label: Morressier Discussion Service API
  slug: morressier-discussionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-discussionservice-api-openapi.yml
- filename: morressier-organizationservice-api-openapi.yml
  format: yaml
  label: Morressier Organization Service API
  slug: morressier-organizationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-organizationservice-api-openapi.yml
- filename: morressier-posterservice-api-openapi.yml
  format: yaml
  label: Morressier Poster Service API
  slug: morressier-posterservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-posterservice-api-openapi.yml
- filename: morressier-spieservice-api-openapi.yml
  format: yaml
  label: Morressier Spie Service API
  slug: morressier-spieservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-spieservice-api-openapi.yml
- filename: morressier-userservice-api-openapi.yml
  format: yaml
  label: Morressier User Service API
  slug: morressier-userservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-userservice-api-openapi.yml
- filename: morressier-event-service-api-openapi.yml
  format: yaml
  label: Morressier Event Service API
  slug: morressier-event-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-event-service-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: morressier.com
  spf: true
hosts:
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: www.morressier.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Morressier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morressier, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Morressier
provider_slug: morressier
slug: morressier-domain-security
source_filename: morressier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.morressier.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: morressier.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/morressier/security/morressier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Science
- Research
- Platform
---
