---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:icam_as_notify@ocio.usda.gov"
  - 0 issue "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usda.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: www.aphis.usda.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: efile.aphis.usda.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: acir.aphis.usda.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Animal and Plant Health Inspection Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Animal and Plant Health Inspection Service, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Animal and Plant Health Inspection Service
provider_slug: animal-and-plant-health-inspection-service
slug: animal-and-plant-health-inspection-service-domain-security
source_filename: animal-and-plant-health-inspection-service-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aphis.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: null\n- host: efile.aphis.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: acir.aphis.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: usda.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:icam_as_notify@ocio.usda.gov\"\n  - 0 issue \"identrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/animal-and-plant-health-inspection-service/security/animal-and-plant-health-inspection-service-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agriculture
- Animal Health
- Animal Welfare
- Biotechnology
- Federal Government
- Import Export
- Permits
- Pest Control
- Plant Health
- Regulatory
- USDA
- Wildlife
---
