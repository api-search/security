---
api_specs:
- filename: cms-energy-authorizations-api-openapi.yml
  format: yaml
  label: CMS Energy Authorizations API
  slug: cms-energy-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-authorizations-api-openapi.yml
- filename: cms-energy-bills-api-openapi.yml
  format: yaml
  label: CMS Energy Bills API
  slug: cms-energy-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-bills-api-openapi.yml
- filename: cms-energy-greenbutton-api-openapi.yml
  format: yaml
  label: CMS Energy GreenButton API
  slug: cms-energy-greenbutton-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-greenbutton-api-openapi.yml
- filename: cms-energy-intervals-api-openapi.yml
  format: yaml
  label: CMS Energy Intervals API
  slug: cms-energy-intervals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-intervals-api-openapi.yml
- filename: cms-energy-meters-api-openapi.yml
  format: yaml
  label: CMS Energy Meters API
  slug: cms-energy-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-meters-api-openapi.yml
- filename: cms-energy-outage-map-api-openapi.yml
  format: yaml
  label: Consumers Energy Outage Map ArcGIS REST API
  slug: cms-energy-outage-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-outage-map-api-openapi.yml
- filename: cms-energy-catalog-api-openapi.yml
  format: yaml
  label: CMS Energy Catalog API
  slug: cms-energy-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-catalog-api-openapi.yml
- filename: cms-energy-service-dashboard-api-openapi.yml
  format: yaml
  label: CMS Energy Service Dashboard API
  slug: cms-energy-service-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-energy/openapi/cms-energy-service-dashboard-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cmsenergy.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: consumersenergy.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
hosts:
- cert_expires: Feb 19 16:59:08 2027 GMT
  host: www.cmsenergy.com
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
- cert_expires: May  1 23:59:59 2027 GMT
  host: www.consumersenergy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 12:10:26 2027 GMT
  host: greenbutton.consumersenergy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CMS Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CMS Energy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CMS Energy
provider_slug: cms-energy
slug: cms-energy-domain-security
source_filename: cms-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cmsenergy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:59:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.consumersenergy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\n- host: greenbutton.consumersenergy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:10:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cmsenergy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: consumersenergy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cms-energy/security/cms-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Electric
- Energy
- Green Button
- Michigan
- Natural Gas
- Utility
- Fortune 500
---
