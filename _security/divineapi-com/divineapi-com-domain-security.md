---
api_specs:
- filename: divineapi-com-daily-tarot-api-openapi.yml
  format: yaml
  label: DivineAPI Daily Tarot API
  slug: divineapi-com-daily-tarot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-daily-tarot-api-openapi.yml
- filename: divineapi-com-fortune-cookie-api-openapi.yml
  format: yaml
  label: DivineAPI Fortune Cookie API
  slug: divineapi-com-fortune-cookie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-fortune-cookie-api-openapi.yml
- filename: divineapi-com-indian-api-api-openapi.yml
  format: yaml
  label: DivineAPI Indian API
  slug: divineapi-com-indian-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-indian-api-api-openapi.yml
- filename: divineapi-com-reports-api-openapi.yml
  format: yaml
  label: DivineAPI Reports API
  slug: divineapi-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-reports-api-openapi.yml
- filename: divineapi-com-western-api-api-openapi.yml
  format: yaml
  label: DivineAPI Western API
  slug: divineapi-com-western-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-western-api-api-openapi.yml
- filename: divineapi-com-western-api-openapi.yml
  format: yaml
  label: DivineAPI Western API
  slug: divineapi-com-western-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-western-api-openapi.yml
- filename: divineapi-com-wisdom-reading-api-openapi.yml
  format: yaml
  label: DivineAPI Wisdom Reading API
  slug: divineapi-com-wisdom-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-wisdom-reading-api-openapi.yml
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
  domain: divineapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 08:48:36 2027 GMT
  host: divineapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 02:00:56 2027 GMT
  host: developers.divineapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: astroapi-3.divineapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DivineAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DivineAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DivineAPI
provider_slug: divineapi-com
slug: divineapi-com-domain-security
source_filename: divineapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: divineapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 08:48:36 2027 GMT\n  hsts: false\n- host: developers.divineapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:00:56 2027 GMT\n  hsts: false\n- host: astroapi-3.divineapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: divineapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/divineapi-com/security/divineapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Astrology
- Data
- Developers
- Platform
- Horoscope
- Numerology
- Tarot
- Vedic Astrology
- Western Astrology
- API Platform
---
