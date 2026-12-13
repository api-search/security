---
api_specs:
- filename: kpler-lng-api-openapi.yml
  format: yaml
  label: Kpler LNG API
  slug: kpler-lng-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-lng-api-openapi.yml
- filename: kpler-aggregations-api-openapi.yml
  format: yaml
  label: Kpler Aggregations API
  slug: kpler-aggregations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-aggregations-api-openapi.yml
- filename: kpler-authentication-api-openapi.yml
  format: yaml
  label: Kpler Authentication API
  slug: kpler-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-authentication-api-openapi.yml
- filename: kpler-facts-api-openapi.yml
  format: yaml
  label: Kpler Facts API
  slug: kpler-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-facts-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: kpler.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: marinetraffic.com
  spf: true
hosts:
- cert_expires: Feb 15 21:46:14 2027 GMT
  host: www.kpler.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 02:19:49 2027 GMT
  host: servicedocs.marinetraffic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 05:43:01 2027 GMT
  host: services.marinetraffic.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kpler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kpler, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kpler
provider_slug: kpler
slug: kpler-domain-security
source_filename: kpler-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kpler.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:46:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: servicedocs.marinetraffic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:19:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: services.marinetraffic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:43:01 2027 GMT\n  hsts: null\ndomains:\n- domain: kpler.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n- domain: marinetraffic.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kpler/security/kpler-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vessel Tracking
- Maritime
- Commodities
- Supply Chain
- AIS
- Trade Flows
- Shipping
- Energy
---
