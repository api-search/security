---
api_specs:
- filename: apogeo-online-account-api-openapi.yml
  format: yaml
  label: Apogeo Account API
  slug: apogeo-online-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-account-api-openapi.yml
- filename: apogeo-online-agentes-api-openapi.yml
  format: yaml
  label: Apogeo Agentes API
  slug: apogeo-online-agentes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-agentes-api-openapi.yml
- filename: apogeo-online-billing-api-openapi.yml
  format: yaml
  label: Apogeo Billing API
  slug: apogeo-online-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-billing-api-openapi.yml
- filename: apogeo-online-comentarios-api-openapi.yml
  format: yaml
  label: Apogeo Comentarios API
  slug: apogeo-online-comentarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-comentarios-api-openapi.yml
- filename: apogeo-online-compartir-api-openapi.yml
  format: yaml
  label: Apogeo Compartir API
  slug: apogeo-online-compartir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-compartir-api-openapi.yml
- filename: apogeo-online-compute-api-openapi.yml
  format: yaml
  label: Apogeo Compute API
  slug: apogeo-online-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-compute-api-openapi.yml
- filename: apogeo-online-descubrimiento-api-openapi.yml
  format: yaml
  label: Apogeo Descubrimiento API
  slug: apogeo-online-descubrimiento-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-descubrimiento-api-openapi.yml
- filename: apogeo-online-floorplans-api-openapi.yml
  format: yaml
  label: Apogeo Floorplans API
  slug: apogeo-online-floorplans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-floorplans-api-openapi.yml
- filename: apogeo-online-geocode-api-openapi.yml
  format: yaml
  label: Apogeo Geocode API
  slug: apogeo-online-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-geocode-api-openapi.yml
- filename: apogeo-online-health-api-openapi.yml
  format: yaml
  label: Apogeo Health API
  slug: apogeo-online-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-health-api-openapi.yml
- filename: apogeo-online-juego-api-openapi.yml
  format: yaml
  label: Apogeo Juego API
  slug: apogeo-online-juego-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-juego-api-openapi.yml
- filename: apogeo-online-manual-api-openapi.yml
  format: yaml
  label: Apogeo Manual API
  slug: apogeo-online-manual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-manual-api-openapi.yml
- filename: apogeo-online-oauth-api-openapi.yml
  format: yaml
  label: Apogeo OAuth API
  slug: apogeo-online-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-oauth-api-openapi.yml
- filename: apogeo-online-personas-api-openapi.yml
  format: yaml
  label: Apogeo Personas API
  slug: apogeo-online-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-personas-api-openapi.yml
- filename: apogeo-online-profile-api-openapi.yml
  format: yaml
  label: Apogeo Profile API
  slug: apogeo-online-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-profile-api-openapi.yml
- filename: apogeo-online-subjects-api-openapi.yml
  format: yaml
  label: Apogeo Subjects API
  slug: apogeo-online-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-subjects-api-openapi.yml
- filename: apogeo-online-techniques-api-openapi.yml
  format: yaml
  label: Apogeo Techniques API
  slug: apogeo-online-techniques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-techniques-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apogeo.online
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 21:14:34 2027 GMT
  host: apogeo.online
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apogeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apogeo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apogeo
provider_slug: apogeo-online
slug: apogeo-online-domain-security
source_filename: apogeo-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apogeo.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:14:34 2027 GMT\n  hsts: false\ndomains:\n- domain: apogeo.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apogeo-online/security/apogeo-online-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Astrology
- Astronomy
- Ephemeris
- MCP
- AI Agents
- Calculations
- Charts
---
