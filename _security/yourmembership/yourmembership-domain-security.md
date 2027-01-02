---
api_specs:
- filename: yourmembership-authentication-api-openapi.yml
  format: yaml
  label: YourMembership Authentication API
  slug: yourmembership-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourmembership/openapi/yourmembership-authentication-api-openapi.yml
- filename: yourmembership-certifications-api-openapi.yml
  format: yaml
  label: YourMembership Certifications API
  slug: yourmembership-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourmembership/openapi/yourmembership-certifications-api-openapi.yml
- filename: yourmembership-commerce-and-sales-api-openapi.yml
  format: yaml
  label: YourMembership Commerce and Sales API
  slug: yourmembership-commerce-and-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourmembership/openapi/yourmembership-commerce-and-sales-api-openapi.yml
- filename: yourmembership-content-and-community-api-openapi.yml
  format: yaml
  label: YourMembership Content and Community API
  slug: yourmembership-content-and-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourmembership/openapi/yourmembership-content-and-community-api-openapi.yml
- filename: yourmembership-events-api-openapi.yml
  format: yaml
  label: YourMembership Events API
  slug: yourmembership-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourmembership/openapi/yourmembership-events-api-openapi.yml
- filename: yourmembership-members-api-openapi.yml
  format: yaml
  label: YourMembership Members API
  slug: yourmembership-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourmembership/openapi/yourmembership-members-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yourmembership.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: careerwebsite.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 22:30:35 2027 GMT
  host: www.yourmembership.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 20:44:19 2027 GMT
  host: ws.yourmembership.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 17:26:09 2027 GMT
  host: api.careerwebsite.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: YourMembership Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YourMembership, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: YourMembership
provider_slug: yourmembership
slug: yourmembership-domain-security
source_filename: yourmembership-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yourmembership.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:30:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ws.yourmembership.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:44:19 2027 GMT\n  hsts: false\n- host: api.careerwebsite.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:26:09 2027 GMT\n  hsts: false\ndomains:\n- domain: yourmembership.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: careerwebsite.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yourmembership/security/yourmembership-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Membership Management
- Association Management
- AMS
- Non-Profit
- Event
- Careers
- Community Brands
- Momentive Software
---
