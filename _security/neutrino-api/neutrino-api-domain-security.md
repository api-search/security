---
api_specs:
- filename: neutrino-api-data-tools-api-openapi.yml
  format: yaml
  label: Neutrino API Data Tools API
  slug: neutrino-api-data-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neutrino-api/openapi/neutrino-api-data-tools-api-openapi.yml
- filename: neutrino-api-geolocation-api-openapi.yml
  format: yaml
  label: Neutrino API Geolocation API
  slug: neutrino-api-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neutrino-api/openapi/neutrino-api-geolocation-api-openapi.yml
- filename: neutrino-api-imaging-api-openapi.yml
  format: yaml
  label: Neutrino API Imaging API
  slug: neutrino-api-imaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neutrino-api/openapi/neutrino-api-imaging-api-openapi.yml
- filename: neutrino-api-security-and-networking-api-openapi.yml
  format: yaml
  label: Neutrino API Security and Networking API
  slug: neutrino-api-security-and-networking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neutrino-api/openapi/neutrino-api-security-and-networking-api-openapi.yml
- filename: neutrino-api-telephony-api-openapi.yml
  format: yaml
  label: Neutrino API Telephony API
  slug: neutrino-api-telephony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neutrino-api/openapi/neutrino-api-telephony-api-openapi.yml
- filename: neutrino-api-www-api-openapi.yml
  format: yaml
  label: Neutrino API WWW API
  slug: neutrino-api-www-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neutrino-api/openapi/neutrino-api-www-api-openapi.yml
- filename: neutrino-api-ecommerce-api-openapi.yml
  format: yaml
  label: Neutrino API Ecommerce API
  slug: neutrino-api-ecommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neutrino-api/openapi/neutrino-api-ecommerce-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neutrinoapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neutrinoapi.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 02:28:02 2027 GMT
  host: www.neutrinoapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 19:13:24 2027 GMT
  host: neutrinoapi.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 19:13:24 2027 GMT
  host: aws.neutrinoapi.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Neutrino API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neutrino API, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Neutrino API
provider_slug: neutrino-api
slug: neutrino-api-domain-security
source_filename: neutrino-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neutrinoapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:28:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: neutrinoapi.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 19:13:24 2027 GMT\n  hsts: false\n- host: aws.neutrinoapi.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 19:13:24 2027 GMT\n  hsts: false\ndomains:\n- domain: neutrinoapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: neutrinoapi.net\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neutrino-api/security/neutrino-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Validation
- Data Tools
- Telephony
- Communications
- SMS
- Voice
- Geolocation
- IP Intelligence
- Security
- Networking
- Fraud Prevention
- E-Commerce
- Payments
- Imaging
- Rendering
- Currency
- Foreign Exchange
---
