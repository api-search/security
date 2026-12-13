---
api_specs:
- filename: ip2location-bulk-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location Bulk IP Geolocation API
  slug: ip2location-bulk-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-bulk-ip-geolocation-api-openapi.yml
- filename: ip2location-domain-whois-api-openapi.yml
  format: yaml
  label: IP2Location Domain WHOIS API
  slug: ip2location-domain-whois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-domain-whois-api-openapi.yml
- filename: ip2location-hosted-domain-api-openapi.yml
  format: yaml
  label: IP2Location Hosted Domain API
  slug: ip2location-hosted-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-hosted-domain-api-openapi.yml
- filename: ip2location-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location IP Geolocation API
  slug: ip2location-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-ip-geolocation-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: ip2location.com
  spf: true
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: ip2location.io
  spf: true
hosts:
- cert_expires: Feb 25 15:22:57 2027 GMT
  host: www.ip2location.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 23:59:59 2027 GMT
  host: api.ip2location.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  6 21:06:57 2027 GMT
  host: www.ip2location.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IP2Location Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IP2Location, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IP2Location
provider_slug: ip2location
slug: ip2location-domain-security
source_filename: ip2location-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ip2location.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:22:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ip2location.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:59:59 2027 GMT\n  hsts: null\n- host: www.ip2location.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:06:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ip2location.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: ip2location.io\n  dnssec: true\n\
  \  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ip2location/security/ip2location-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- IP Geolocation
- IP Intelligence
- WHOIS
- Proxy Detection
- Public APIs
---
