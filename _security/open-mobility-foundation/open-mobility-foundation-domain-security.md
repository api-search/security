---
api_specs:
- filename: open-mobility-foundation-events-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Events API
  slug: open-mobility-foundation-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-events-api-openapi.yml
- filename: open-mobility-foundation-geographies-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Geographies API
  slug: open-mobility-foundation-geographies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-geographies-api-openapi.yml
- filename: open-mobility-foundation-geographies-json-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Geographies.json API
  slug: open-mobility-foundation-geographies-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-geographies-json-api-openapi.yml
- filename: open-mobility-foundation-jurisdictions-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Jurisdictions API
  slug: open-mobility-foundation-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-jurisdictions-api-openapi.yml
- filename: open-mobility-foundation-jurisdictions-json-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Jurisdictions.json API
  slug: open-mobility-foundation-jurisdictions-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-jurisdictions-json-api-openapi.yml
- filename: open-mobility-foundation-metrics-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Metrics API
  slug: open-mobility-foundation-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-metrics-api-openapi.yml
- filename: open-mobility-foundation-policies-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Policies API
  slug: open-mobility-foundation-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-policies-api-openapi.yml
- filename: open-mobility-foundation-policies-json-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Policies.json API
  slug: open-mobility-foundation-policies-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-policies-json-api-openapi.yml
- filename: open-mobility-foundation-reports-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Reports API
  slug: open-mobility-foundation-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-reports-api-openapi.yml
- filename: open-mobility-foundation-requirements-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Requirements API
  slug: open-mobility-foundation-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-requirements-api-openapi.yml
- filename: open-mobility-foundation-stops-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Stops API
  slug: open-mobility-foundation-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-stops-api-openapi.yml
- filename: open-mobility-foundation-telemetry-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Telemetry API
  slug: open-mobility-foundation-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-telemetry-api-openapi.yml
- filename: open-mobility-foundation-trips-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Trips API
  slug: open-mobility-foundation-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-trips-api-openapi.yml
- filename: open-mobility-foundation-value-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Value API
  slug: open-mobility-foundation-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-value-api-openapi.yml
- filename: open-mobility-foundation-vehicles-api-openapi.yml
  format: yaml
  label: Open Mobility Foundation Vehicles API
  slug: open-mobility-foundation-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-mobility-foundation/openapi/open-mobility-foundation-vehicles-api-openapi.yml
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
  domain: openmobilityfoundation.org
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 02:23:47 2027 GMT
  host: www.openmobilityfoundation.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Open Mobility Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Mobility Foundation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Open Mobility Foundation
provider_slug: open-mobility-foundation
slug: open-mobility-foundation-domain-security
source_filename: open-mobility-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openmobilityfoundation.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 02:23:47 2027 GMT\n  hsts: false\ndomains:\n- domain: openmobilityfoundation.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-mobility-foundation/security/open-mobility-foundation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Mobility
- Open Source
- Open Standard
- Transportation
- Cities
- Micromobility
- Data Specifications
---
