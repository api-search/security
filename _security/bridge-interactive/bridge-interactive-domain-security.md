---
api_specs:
- filename: bridge-interactive-agents-api-openapi.yml
  format: yaml
  label: Bridge Interactive Agents API
  slug: bridge-interactive-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-agents-api-openapi.yml
- filename: bridge-interactive-listings-api-openapi.yml
  format: yaml
  label: Bridge Interactive Listings API
  slug: bridge-interactive-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-listings-api-openapi.yml
- filename: bridge-interactive-offices-api-openapi.yml
  format: yaml
  label: Bridge Interactive Offices API
  slug: bridge-interactive-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-offices-api-openapi.yml
- filename: bridge-interactive-open-houses-api-openapi.yml
  format: yaml
  label: Bridge Interactive Open Houses API
  slug: bridge-interactive-open-houses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-open-houses-api-openapi.yml
- filename: bridge-interactive-reso-web-api-api-openapi.yml
  format: yaml
  label: Bridge Interactive RESO Web API
  slug: bridge-interactive-reso-web-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-reso-web-api-api-openapi.yml
- filename: bridge-interactive-webhooks-api-openapi.yml
  format: yaml
  label: Bridge Interactive Webhooks API
  slug: bridge-interactive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-webhooks-api-openapi.yml
- filename: bridge-interactive-property-api-openapi.yml
  format: yaml
  label: Bridge Interactive Property API
  slug: bridge-interactive-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-property-api-openapi.yml
- filename: bridge-interactive-member-api-openapi.yml
  format: yaml
  label: Bridge Interactive Member API
  slug: bridge-interactive-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-member-api-openapi.yml
- filename: bridge-interactive-office-api-openapi.yml
  format: yaml
  label: Bridge Interactive Office API
  slug: bridge-interactive-office-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridge-interactive/openapi/bridge-interactive-office-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bridgeinteractive.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bridgedataoutput.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: www.bridgeinteractive.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: bridgedataoutput.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 07:05:54 2027 GMT
  host: api.bridgedataoutput.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bridge Interactive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bridge Interactive, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bridge Interactive
provider_slug: bridge-interactive
slug: bridge-interactive-domain-security
source_filename: bridge-interactive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bridgeinteractive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: null\n- host: bridgedataoutput.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bridgedataoutput.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 07:05:54 2027 GMT\n  hsts: null\ndomains:\n- domain: bridgeinteractive.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bridgedataoutput.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bridge-interactive/security/bridge-interactive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- MLS
- RESO
- Listings
- Property Data
---
