---
api_specs:
- filename: rest-countries-all-api-openapi.yml
  format: yaml
  label: REST Countries All API
  slug: rest-countries-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-all-api-openapi.yml
- filename: rest-countries-alpha-api-openapi.yml
  format: yaml
  label: REST Countries Alpha API
  slug: rest-countries-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-alpha-api-openapi.yml
- filename: rest-countries-capital-api-openapi.yml
  format: yaml
  label: REST Countries Capital API
  slug: rest-countries-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-capital-api-openapi.yml
- filename: rest-countries-currency-api-openapi.yml
  format: yaml
  label: REST Countries Currency API
  slug: rest-countries-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-currency-api-openapi.yml
- filename: rest-countries-demonym-api-openapi.yml
  format: yaml
  label: REST Countries Demonym API
  slug: rest-countries-demonym-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-demonym-api-openapi.yml
- filename: rest-countries-independent-api-openapi.yml
  format: yaml
  label: REST Countries Independent API
  slug: rest-countries-independent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-independent-api-openapi.yml
- filename: rest-countries-language-api-openapi.yml
  format: yaml
  label: REST Countries Language API
  slug: rest-countries-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-language-api-openapi.yml
- filename: rest-countries-name-api-openapi.yml
  format: yaml
  label: REST Countries Name API
  slug: rest-countries-name-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-name-api-openapi.yml
- filename: rest-countries-region-api-openapi.yml
  format: yaml
  label: REST Countries Region API
  slug: rest-countries-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-region-api-openapi.yml
- filename: rest-countries-subregion-api-openapi.yml
  format: yaml
  label: REST Countries Subregion API
  slug: rest-countries-subregion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-subregion-api-openapi.yml
- filename: rest-countries-translation-api-openapi.yml
  format: yaml
  label: REST Countries Translation API
  slug: rest-countries-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-translation-api-openapi.yml
- filename: rest-countries-countries-api-openapi.yml
  format: yaml
  label: REST Countries API
  slug: rest-countries-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-countries-api-openapi.yml
- filename: rest-countries-aggregates-api-openapi.yml
  format: yaml
  label: REST Countries Aggregates API
  slug: rest-countries-aggregates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-aggregates-api-openapi.yml
- filename: rest-countries-currencies-api-openapi.yml
  format: yaml
  label: REST Countries Currencies API
  slug: rest-countries-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-currencies-api-openapi.yml
- filename: rest-countries-email-intelligence-api-openapi.yml
  format: yaml
  label: REST Countries Email Intelligence API
  slug: rest-countries-email-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-email-intelligence-api-openapi.yml
- filename: rest-countries-ip-api-openapi.yml
  format: yaml
  label: REST Countries IP API
  slug: rest-countries-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-ip-api-openapi.yml
- filename: rest-countries-user-agent-api-openapi.yml
  format: yaml
  label: REST Countries User Agent API
  slug: rest-countries-user-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-countries/openapi/rest-countries-user-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: restcountries.com
  spf: true
hosts:
- cert_expires: Mar  4 22:05:07 2027 GMT
  host: restcountries.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 03:56:25 2027 GMT
  host: api.restcountries.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: REST Countries Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for REST Countries, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: REST Countries
provider_slug: rest-countries
slug: rest-countries-domain-security
source_filename: rest-countries-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: restcountries.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:05:07 2027 GMT\n  hsts: false\n- host: api.restcountries.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:56:25 2027 GMT\n  hsts: null\ndomains:\n- domain: restcountries.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rest-countries/security/rest-countries-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Countries
- Geocoding
- Geography
- ISO 3166
- Open Source
- Public APIs
- Reference Data
- Currency
- Language
- Capital
- Regions
- Subregions
- Translation
---
