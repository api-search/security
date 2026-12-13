---
api_specs:
- filename: lifebyspot-enrollments-api-openapi.yml
  format: yaml
  label: Enrollments
  slug: enrollments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-enrollments-api-openapi.yml
- filename: lifebyspot-events-api-openapi.yml
  format: yaml
  label: Events
  slug: events
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-events-api-openapi.yml
- filename: lifebyspot-bearer-token-api-openapi.yml
  format: yaml
  label: Spot Insurance Bearer Token API
  slug: lifebyspot-bearer-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-bearer-token-api-openapi.yml
- filename: lifebyspot-quote-v1-api-openapi.yml
  format: yaml
  label: Spot Insurance Quote v1 API
  slug: lifebyspot-quote-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifebyspot/openapi/lifebyspot-quote-v1-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: getspot.com
  spf: true
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: www.getspot.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spot Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spot Insurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spot Insurance
provider_slug: lifebyspot
slug: lifebyspot-domain-security
source_filename: lifebyspot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getspot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: getspot.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lifebyspot/security/lifebyspot-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Insurance
- Embedded
- Finance
---
