---
api_specs:
- filename: everyonesocial-endpoints-content-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Content API
  slug: everyonesocial-endpoints-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-content-api-openapi.yml
- filename: everyonesocial-endpoints-disclosure-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Disclosure API
  slug: everyonesocial-endpoints-disclosure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-disclosure-api-openapi.yml
- filename: everyonesocial-endpoints-group-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Group API
  slug: everyonesocial-endpoints-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-group-api-openapi.yml
- filename: everyonesocial-endpoints-sharestat-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - ShareStat API
  slug: everyonesocial-endpoints-sharestat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-sharestat-api-openapi.yml
- filename: everyonesocial-publish-content-process-api-openapi.yml
  format: yaml
  label: EveryoneSocial Publish Content Process API
  slug: everyonesocial-publish-content-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-publish-content-process-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: everyonesocial.com
  spf: true
hosts:
- cert_expires: Jan  4 19:48:44 2027 GMT
  host: everyonesocial.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EveryoneSocial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EveryoneSocial, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EveryoneSocial
provider_slug: everyonesocial
slug: everyonesocial-domain-security
source_filename: everyonesocial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everyonesocial.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 19:48:44 2027 GMT\n  hsts: false\ndomains:\n- domain: everyonesocial.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everyonesocial/security/everyonesocial-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Employee Advocacy
- Marketing
- Software-as-a-Service
- Enterprise
---
