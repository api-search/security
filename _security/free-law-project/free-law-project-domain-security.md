---
api_specs:
- filename: free-law-project-alerts-api-openapi.yml
  format: yaml
  label: Free Law Project Alerts API
  slug: free-law-project-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-alerts-api-openapi.yml
- filename: free-law-project-case-law-api-openapi.yml
  format: yaml
  label: Free Law Project Case Law API
  slug: free-law-project-case-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-case-law-api-openapi.yml
- filename: free-law-project-citations-api-openapi.yml
  format: yaml
  label: Free Law Project Citations API
  slug: free-law-project-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-citations-api-openapi.yml
- filename: free-law-project-financial-disclosures-api-openapi.yml
  format: yaml
  label: Free Law Project Financial Disclosures API
  slug: free-law-project-financial-disclosures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-financial-disclosures-api-openapi.yml
- filename: free-law-project-judges-api-openapi.yml
  format: yaml
  label: Free Law Project Judges API
  slug: free-law-project-judges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-judges-api-openapi.yml
- filename: free-law-project-oral-arguments-api-openapi.yml
  format: yaml
  label: Free Law Project Oral Arguments API
  slug: free-law-project-oral-arguments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-oral-arguments-api-openapi.yml
- filename: free-law-project-pacer-api-openapi.yml
  format: yaml
  label: Free Law Project PACER API
  slug: free-law-project-pacer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-pacer-api-openapi.yml
- filename: free-law-project-recap-api-openapi.yml
  format: yaml
  label: Free Law Project RECAP API
  slug: free-law-project-recap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-recap-api-openapi.yml
- filename: free-law-project-search-api-openapi.yml
  format: yaml
  label: Free Law Project Search API
  slug: free-law-project-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-search-api-openapi.yml
- filename: free-law-project-tags-api-openapi.yml
  format: yaml
  label: Free Law Project Tags API
  slug: free-law-project-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-law-project/openapi/free-law-project-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:caa-violations@free.law"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: free.law
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 iodef "mailto:caa-violations@free.law"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: courtlistener.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 02:03:45 2027 GMT
  host: free.law
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: www.courtlistener.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Free Law Project Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Free Law Project, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Free Law Project
provider_slug: free-law-project
slug: free-law-project-domain-security
source_filename: free-law-project-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: free.law\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.courtlistener.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: free.law\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:caa-violations@free.law\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: courtlistener.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0\
  \ issue \"amazon.com\"\n  - 0 iodef \"mailto:caa-violations@free.law\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/free-law-project/security/free-law-project-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Courts
- Justice
- Legal
- Transparency
---
