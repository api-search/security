---
api_specs:
- filename: dell-technologies-enterprise-it-api-openapi.yml
  format: yaml
  label: Dell Technologies Enterprise IT API
  slug: dell-technologies-enterprise-it-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dell-technologies/openapi/dell-technologies-enterprise-it-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; account=b34fd286db03ccad020f0a75010dd75544eaf2b967195b4becb6460c924d35c9"
  - 0 contactemail "pkiadmin@dell.com"
  - 0 iodef "mailto:pkiadmin@dell.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dell.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - miro
  - openai
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.dell.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: developer.dell.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dell Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dell Technologies, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dell Technologies
provider_slug: dell-technologies
slug: dell-technologies-domain-security
source_filename: dell-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.dell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dell.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; account=b34fd286db03ccad020f0a75010dd75544eaf2b967195b4becb6460c924d35c9\"\n  - 0 contactemail \"pkiadmin@dell.com\"\n  - 0 iodef \"mailto:pkiadmin@dell.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n \
  \ dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dell-technologies/security/dell-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Enterprise IT
- Infrastructure
- Servers
- Storage
- Cloud
- Automation
---
