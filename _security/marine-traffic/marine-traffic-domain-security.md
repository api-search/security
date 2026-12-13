---
api_specs:
- filename: marine-traffic-ais-api-api-openapi.yml
  format: yaml
  label: MarineTraffic AIS API
  slug: marine-traffic-ais-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-ais-api-api-openapi.yml
- filename: marine-traffic-balances-api-openapi.yml
  format: yaml
  label: MarineTraffic Balances API
  slug: marine-traffic-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-balances-api-openapi.yml
- filename: marine-traffic-fleets-api-openapi.yml
  format: yaml
  label: MarineTraffic Fleets API
  slug: marine-traffic-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-fleets-api-openapi.yml
- filename: marine-traffic-passage-plans-api-openapi.yml
  format: yaml
  label: MarineTraffic Passage Plans API
  slug: marine-traffic-passage-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-passage-plans-api-openapi.yml
- filename: marine-traffic-port-events-api-openapi.yml
  format: yaml
  label: MarineTraffic Port Events API
  slug: marine-traffic-port-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-port-events-api-openapi.yml
- filename: marine-traffic-ports-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Ports Information API
  slug: marine-traffic-ports-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-ports-information-api-openapi.yml
- filename: marine-traffic-reverse-geocoding-api-openapi.yml
  format: yaml
  label: MarineTraffic Reverse Geocoding API
  slug: marine-traffic-reverse-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-reverse-geocoding-api-openapi.yml
- filename: marine-traffic-routing-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Routing Information API
  slug: marine-traffic-routing-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-routing-information-api-openapi.yml
- filename: marine-traffic-search-vessel-api-openapi.yml
  format: yaml
  label: MarineTraffic Search Vessel API
  slug: marine-traffic-search-vessel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-search-vessel-api-openapi.yml
- filename: marine-traffic-single-vessel-events-api-openapi.yml
  format: yaml
  label: MarineTraffic Single Vessel Events API
  slug: marine-traffic-single-vessel-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-single-vessel-events-api-openapi.yml
- filename: marine-traffic-vessel-historical-track-api-openapi.yml
  format: yaml
  label: MarineTraffic Vessel Historical Track API
  slug: marine-traffic-vessel-historical-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-vessel-historical-track-api-openapi.yml
- filename: marine-traffic-vessel-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Vessel Information API
  slug: marine-traffic-vessel-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-vessel-information-api-openapi.yml
- filename: marine-traffic-vessel-positions-legacy-api-api-openapi.yml
  format: yaml
  label: MarineTraffic Vessel Positions (Legacy API) API
  slug: marine-traffic-vessel-positions-legacy-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-vessel-positions-legacy-api-api-openapi.yml
- filename: marine-traffic-voyage-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Voyage Information API
  slug: marine-traffic-voyage-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-voyage-information-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: marinetraffic.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: kpler.com
  spf: true
hosts:
- cert_expires: Feb  4 05:43:01 2027 GMT
  host: www.marinetraffic.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MarineTraffic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MarineTraffic, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MarineTraffic
provider_slug: marine-traffic
slug: marine-traffic-domain-security
source_filename: marine-traffic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.marinetraffic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:43:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.kpler.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:46:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: servicedocs.marinetraffic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:19:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: marinetraffic.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: kpler.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marine-traffic/security/marine-traffic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AIS
- Maritime
- Vessel Tracking
- Shipping
- Ports
- Voyage Forecasting
- Geospatial
- Kpler
---
