---
api_specs:
- filename: ip2location-io-bulk-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location.io Bulk IP Geolocation API
  slug: ip2location-io-bulk-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-bulk-ip-geolocation-api-openapi.yml
- filename: ip2location-io-domain-whois-api-openapi.yml
  format: yaml
  label: IP2Location.io Domain WHOIS API
  slug: ip2location-io-domain-whois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-domain-whois-api-openapi.yml
- filename: ip2location-io-hosted-domain-api-openapi.yml
  format: yaml
  label: IP2Location.io Hosted Domain API
  slug: ip2location-io-hosted-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-hosted-domain-api-openapi.yml
- filename: ip2location-io-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location.io IP Geolocation API
  slug: ip2location-io-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-ip-geolocation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ip2location.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Mar  6 21:06:57 2027 GMT
  host: www.ip2location.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 21:06:57 2027 GMT
  host: api.ip2location.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 21:06:57 2027 GMT
  host: bulk.ip2location.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IP2Location.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IP2Location.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: IP2Location.io
provider_slug: ip2location-io
slug: ip2location-io-domain-security
source_filename: ip2location-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ip2location.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:06:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ip2location.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:06:57 2027 GMT\n  hsts: null\n- host: bulk.ip2location.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:06:57 2027 GMT\n  hsts: null\ndomains:\n- domain: ip2location.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"\
  letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ip2location-io/security/ip2location-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- IP Geolocation
- IP Intelligence
- Proxy Detection
- Fraud Prevention
- WHOIS
- Domains
- Cybersecurity
---
