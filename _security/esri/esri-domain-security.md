---
api_specs:
- filename: esri-auth-api-openapi.yml
  format: yaml
  label: Esri Auth API
  slug: esri-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esri/openapi/esri-auth-api-openapi.yml
- filename: esri-geocoding-api-openapi.yml
  format: yaml
  label: Esri Geocoding API
  slug: esri-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esri/openapi/esri-geocoding-api-openapi.yml
- filename: esri-routing-api-openapi.yml
  format: yaml
  label: Esri Routing API
  slug: esri-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esri/openapi/esri-routing-api-openapi.yml
- filename: esri-places-api-openapi.yml
  format: yaml
  label: Esri Places API
  slug: esri-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esri/openapi/esri-places-api-openapi.yml
- filename: esri-portal-api-openapi.yml
  format: yaml
  label: Esri Portal API
  slug: esri-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esri/openapi/esri-portal-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 iodef "mailto:vkeymaster@esri.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: esri.com
  spf: true
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazontrust.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "awstrust.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: arcgis.com
  spf: true
hosts:
- cert_expires: Dec 10 23:59:59 2026 GMT
  host: www.esri.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: developers.arcgis.com
  hsts: true
  hsts_max_age: 6307200
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: www.arcgis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Esri Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Esri, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Esri
provider_slug: esri
slug: esri-domain-security
source_filename: esri-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.esri.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 10 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developers.arcgis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 6307200\n- host: www.arcgis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: esri.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:vkeymaster@esri.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n- domain: arcgis.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"amazontrust.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esri/security/esri-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Geographic
- Geospatial
- GIS
- Location
- Mapping
- Maps
- Spatial Analysis
- Geocoding
- Routing
---
