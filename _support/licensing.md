---
title: "Licensing reference"
description: "Find out more about IBM Event Automation licenses."
permalink: /support/licensing/
toc: true
section: "IBM Event Automation support"
cardType: "large"
order: 3
layout: pagesInsideCollection
---

Find out more about {{site.data.reuse.ea_long}} licenses and related topics. 

**Important:** {{site.data.reuse.ea_short}} requires the IBM License Service to be installed. For more information see [tracking license usage](#tracking-license-usage).

## Available licenses

Your use of {{site.data.reuse.ea_long}} and its capabilities must conform to the license agreement that you purchased.

The following sections list license information that must be specified when you create an {{site.data.reuse.es_name}}, {{site.data.reuse.eem_name}}, or {{site.data.reuse.ep_name}} instance. The required license depends on the program that you purchased and the intended use.

From the relevant table in the sections that follow, choose the value for the following parameters that matches your license agreement.

- The license ID (`spec.license.license`) field must contain the license identifier (ID) for the program that you purchased.
- The license use (`spec.license.use`) field must match the intended product usage that you purchased.
- The license acceptance (`spec.license.accept`) field must be set to `true` to indicate the acceptance of the license agreement and to proceed with installation.
- The license metric (`spec.license.metric`) field is the charging metric for the license that you purchased.

**Note:** 

- The `spec.license.metric` field is an available option only in {{site.data.reuse.eem_name}}. You can deploy {{site.data.reuse.eem_name}} with a usage-based license, where usage is tracked and charged by the number of API calls handled by {{site.data.reuse.eem_name}}. Usage is reported automatically to the [IBM License Service](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.0?topic=administering-deploying-license-service){:target="_blank"}, where usage can be tracked, monitored, and audited. Setting license metric (`spec.license.metric`) to `MONTHLY_API_CALL` and License ID (`spec.license.license`) to `{{site.data.reuse.eem_ubp_license_id}}` configures the usage-based license, and sets {{site.data.reuse.eem_name}} to automatically track API usage.

- For {{site.data.reuse.ibm_flink_operator}}, the license configuration parameters to include in the `FlinkDeployment` custom resource are the following:

  ```yaml
  spec:
    flinkConfiguration:
      license.use: <license-use-value>
      license.license: <license-id>
      license.accept: 'true'
  ```

  Where:

  - `<license-use-value>` must match the intended product usage that you purchased.
  - `<license-id>` is the [license identifier]({{ 'support/licensing/#available-licenses' | relative_url }}) (ID) for the program that you purchased.

### {{site.data.reuse.ea_long}} license information

See the following table for license details, included capabilities, and usage options for {{site.data.reuse.ea_long}} licenses. For information about end of support dates, see the [product lifecycle documentation](https://www.ibm.com/support/pages/lifecycle/search?q=5900-AXM){:target="_blank"}.

For end of support licenses of {{site.data.reuse.ea_short}}, see the [earlier licenses]({{ '/support/eos-licenses/' | relative_url }}).

| Program   | License ID (`spec.license.license`)  | Included capabilities | License use <br> (`spec.license.use`) | License metric <br> (`spec.license.metric`) | 
----------|------------------------|-----------------------------------------|--------------------------------------|--------------------------------------------|
| {{site.data.reuse.ea_long}} 1.2.0.0 | [**L-CYBH-K48BZQ**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-CYBH-K48BZQ){:target="_blank"} | - {{site.data.reuse.es_name}} 11.8.0 and later <br><br> - {{site.data.reuse.eem_name}} 11.6.0 and later <br><br> - {{site.data.reuse.ep_name}} 1.4.0 and later <br><br>| - `EventAutomationNonProduction`  <br> <br> - `EventAutomationProduction` <br> <br> - `EventAutomationDevelopment` |  N/A |
| {{site.data.reuse.ea_long}} 1.1.0.0 | [**L-AUKS-FKVXVL**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-AUKS-FKVXVL){:target="_blank"} | - {{site.data.reuse.es_name}} 11.5.2 to 11.7.0 <br><br> - {{site.data.reuse.eem_name}} 11.4.0 to 11.5.1 <br><br> - {{site.data.reuse.ep_name}} 1.2.3 to 1.3.2 | - `EventAutomationNonProduction`  <br> <br> - `EventAutomationProduction` <br> <br> - `EventAutomationDevelopment` <br> <br> **Note:** <br> The `EventAutomationDevelopment` option is available for {{site.data.reuse.es_name}} 11.5.1, {{site.data.reuse.eem_name}} 11.4.0, and {{site.data.reuse.ep_name}} 1.2.2, and all later versions. |  N/A |
| &nbsp; | [**L-KCVZ-JL5CRM**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-KCVZ-JL5CRM){:target="_blank"} | - {{site.data.reuse.es_name}} 11.5.0 to 11.7.0 <br><br> - {{site.data.reuse.eem_name}} 11.3.0 to 11.3.2 <br><br> - {{site.data.reuse.ep_name}} 1.2.0 to 1.2.4 | &nbsp; |  &nbsp; |

<!-- 
| Program   | Included capabilities  | License ID (`spec.license.license`) | License use <br> (`spec.license.use`) | License metric <br> (`spec.license.metric`) | 
----------|------------------------|-----------------------------------------|--------------------------------------|--------------------------------------------|
| {{site.data.reuse.ea_long}} 1.1.0.0 | - {{site.data.reuse.es_name}} 11.5.0 and later <br><br> - {{site.data.reuse.eem_name}} 11.3.0 and later <br><br> - {{site.data.reuse.ep_name}} 1.2.0 and later | [**L-KCVZ-JL5CRM**](https://www.ibm.com/support/customer/csol/terms/?id=L-KCVZ-JL5CRM&lc=en#detail-document){:target="_blank"}  | - `EventAutomationNonProduction`  <br> <br> - `EventAutomationProduction` <br> <br> - `EventAutomationDevelopment` <br> <br> **Note:** The `EventAutomationDevelopment` option is available for {{site.data.reuse.es_name}} 11.5.1, {{site.data.reuse.eem_name}} 11.4.0, and {{site.data.reuse.ep_name}} 1.2.2, and later versions. |  N/A |
| {{site.data.reuse.ea_long}} 1.0.0.0 |  - {{site.data.reuse.es_name}} 11.2.0 to 11.4.0 <br><br> - {{site.data.reuse.eem_name}} 11.0.0 to 11.2.3 <br><br> - {{site.data.reuse.ep_name}} 1.0.0 to 1.1.9 | [**L-HRZF-DWHH7A**](https://www.ibm.com/support/customer/csol/terms/?id=L-HRZF-DWHH7A&lc=en#detail-document){:target="_blank"}  | - `EventAutomationNonProduction` <br> <br> - `EventAutomationProduction` |  N/A |
-->

### {{site.data.reuse.ipaas_name}} license information

See the following table for license details, included capabilities, and usage options for {{site.data.reuse.ipaas_name}} licenses. For information about end of support dates, see the [product lifecycle documentation](https://www.ibm.com/support/pages/lifecycle/search/?q=ibm%20webMethods%20hybrid%20integration){:target="_blank"}.


| Program   | License ID (`spec.license.license`)  | Included capabilities | License use <br> (`spec.license.use`) | License metric <br> (`spec.license.metric`) | 
----------|------------------------|-----------------------------------------|--------------------------------------|--------------------------------------------|
| {{site.data.reuse.ipaas_name}} 11.2 | [**L-SBZZ-CNR329**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-SBZZ-CNR329){:target="_blank"} | - {{site.data.reuse.es_name}} 11.8.0 and later <br><br> - {{site.data.reuse.eem_name}} 11.6.0 to 11.8.2 <br><br> - {{site.data.reuse.ep_name}} 1.4.0 and later <br><br>| - `WebMethodsHybridIntegrationNonProduction`  <br> <br> - `WebMethodsHybridIntegrationProduction` <br> <br> - `WebMethodsHybridIntegrationDevelopment` | - {{site.data.reuse.es_name}} and {{site.data.reuse.ep_name}}: `VIRTUAL_PROCESSOR_CORE` <br> <br> - {{site.data.reuse.eem_name}}: `MONTHLY_API_CALL` |

### {{site.data.reuse.cp4i-new}} license information

See the following table for license details, included capabilities, and usage options for {{site.data.reuse.cp4i-new}} (formerly {{site.data.reuse.cp4i}}) licenses. For information about end of support dates, see the [product lifecycle documentation](https://www.ibm.com/support/pages/lifecycle/search/?q=5737I89){:target="_blank"}.


For end of support licenses, see the [earlier licenses]({{ '/support/eos-licenses/' | relative_url }}).

| Program   | License ID (`spec.license.license`)  | Included capabilities | License use (`spec.license.use`) | License metric (`spec.license.metric`) | 
----------|------------------------|-----------------------------------------|--------------------------------------|--------------------------------------------|
| {{site.data.reuse.cp4i-new}} Consumption 16.2.2 <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.2?topic=planning-licensing){:target="_blank"}. | [**L-AYUD-UEG8GA**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-AYUD-UEG8GA){:target="_blank"} | {{site.data.reuse.eem_name}} 11.10.0 and later | -`IntegrationSoftwareConsumptionNonProduction`  <br> <br> -`IntegrationSoftwareConsumptionProduction` <br> <br> - `IntegrationSoftwareConsumptionDevelopment` | `MONTHLY_API_CALL`
| {{site.data.reuse.cp4i-new}} Capacity 16.2.2 Full <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.2?topic=planning-licensing){:target="_blank"}. | [**L-ZQRR-PJL9T4**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-ZQRR-PJL9T4){:target="_blank"} | - {{site.data.reuse.es_name}} 13.2.0 and later <br> <br> - {{site.data.reuse.eem_name}} 11.10.0 and later | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
| {{site.data.reuse.cp4i-new}} Capacity 16.2.2 Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.2?topic=planning-licensing){:target="_blank"}. | [**L-JUCL-7PARRZ**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-JUCL-7PARRZ){:target="_blank"} | - {{site.data.reuse.es_name}} 13.2.0 and later <br> <br> - {{site.data.reuse.eem_name}} 11.10.0 and later | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
| {{site.data.reuse.cp4i-new}} Capacity 16.2.2 API Calls <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.2?topic=planning-licensing){:target="_blank"}. | [**L-JYKK-SKNN6C**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-JYKK-SKNN6C){:target="_blank"} | <br> <br> - {{site.data.reuse.eem_name}} 11.10.0 and later|   -`CloudPakForIntegrationProduction` | `MONTHLY_API_CALL` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}. <br> <br> Setting this metric and the related license ID configures the usage-based license. <br> <br> **Note:** For more information about what is charged when using the `MONTHLY_API_CALL` license reporting metric with {{site.data.reuse.eem_name}}, see [the {{site.data.reuse.eem_name}} usage-based pricing example]({{ 'eem/installing/planning/#example-deployment-usage-based-pricing' | relative_url }}).
| {{site.data.reuse.cp4i-new}} Consumption 16.2 <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.1?topic=planning-licensing){:target="_blank"}. | [**L-HRAV-KRAE8U**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-HRAV-KRAE8U){:target="_blank"} | {{site.data.reuse.eem_name}} 11.9.0 to 11.9.1 | -`IntegrationSoftwareConsumptionNonProduction`  <br> <br> -`IntegrationSoftwareConsumptionProduction` <br> <br> - `IntegrationSoftwareConsumptionDevelopment` | `MONTHLY_API_CALL`
| {{site.data.reuse.cp4i-new}} Capacity 16.2.1 Full <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.1?topic=planning-licensing){:target="_blank"}. | [**L-VCNK-GTT2F3**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-VCNK-GTT2F3){:target="_blank"} | - {{site.data.reuse.es_name}} 13.0.3 to 13.1.0 <br> <br> - {{site.data.reuse.eem_name}} 11.9.0 to 11.9.1 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
| {{site.data.reuse.cp4i-new}} Capacity 16.2.1 Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.1?topic=planning-licensing){:target="_blank"}. | [**L-DPTV-SYNAFJ**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-DPTV-SYNAFJ){:target="_blank"} | - {{site.data.reuse.es_name}} 13.0.3 to 13.1.0 <br> <br> - {{site.data.reuse.eem_name}} 11.9.0 to 11.9.1 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
| {{site.data.reuse.cp4i-new}} Capacity 16.2.1 API Calls <br> <br> For more information, see the [{{site.data.reuse.cp4i-new}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.1?topic=planning-licensing){:target="_blank"}. | [**L-JPYS-XJV9ZL**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-JPYS-XJV9ZL){:target="_blank"} | <br> <br> - {{site.data.reuse.eem_name}} 11.9.0 to 11.9.1 |   -`CloudPakForIntegrationProduction` | `MONTHLY_API_CALL` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}. <br> <br> Setting this metric and the related license ID configures the usage-based license. <br> <br> **Note:** For more information about what is charged when using the `MONTHLY_API_CALL` license reporting metric with {{site.data.reuse.eem_name}}, see [the {{site.data.reuse.eem_name}} usage-based pricing example]({{ 'eem/installing/planning/#example-deployment-usage-based-pricing' | relative_url }}).
| {{site.data.reuse.cp4i}} 16.2.0 Full <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.0?topic=planning-licensing){:target="_blank"}. | [**L-VEMB-RABZSN**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-VEMB-RABZSN){:target="_blank"} | - {{site.data.reuse.es_name}} 13.0.0 to 13.0.2 <br> <br> - {{site.data.reuse.eem_name}} 11.8.0 to 11.8.2 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
| {{site.data.reuse.cp4i}} 16.2.0 Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.0?topic=planning-licensing){:target="_blank"}. | [**L-UHEB-WGGTYF**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-UHEB-WGGTYF){:target="_blank"} | - {{site.data.reuse.es_name}} 13.0.0 to 13.0.2 <br> <br> - {{site.data.reuse.eem_name}} 11.8.0 to 11.8.2 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
| {{site.data.reuse.cp4i}} 16.2.0 API Calls <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.2.0?topic=planning-licensing){:target="_blank"}. | [**L-QXEH-527JUB**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-QXEH-527JUB){:target="_blank"} | <br> <br> - {{site.data.reuse.eem_name}} 11.8.0 to 11.8.2|   -`CloudPakForIntegrationProduction` | `MONTHLY_API_CALL` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}. <br> <br> Setting this metric and the related license ID configures the usage-based license. <br> <br> **Note:** For more information about what is charged when using the `MONTHLY_API_CALL` license reporting metric with {{site.data.reuse.eem_name}}, see [the {{site.data.reuse.eem_name}} usage-based pricing example]({{ 'eem/installing/planning/#example-deployment-usage-based-pricing' | relative_url }}).
| {{site.data.reuse.cp4i}} 16.1.3 including the Cloud Pak for Integration Agent and {{site.data.reuse.es_name}} DR Full <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.3?topic=planning-licensing){:target="_blank"}. | [**L-EEPY-X55F4E**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-EEPY-X55F4E){:target="_blank"} | - {{site.data.reuse.es_name}} 12.3.0 and 12.3.1 <br> <br> - {{site.data.reuse.eem_name}} 11.7.3 and 11.7.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.3 including the Cloud Pak for Integration Agent and {{site.data.reuse.es_name}} DR Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.3?topic=planning-licensing){:target="_blank"}. | [**L-YKPH-DG8FFX**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-YKPH-DG8FFX){:target="_blank"} | - {{site.data.reuse.es_name}} 12.3.0 and 12.3.1 <br> <br> - {{site.data.reuse.eem_name}} 11.7.3 and 11.7.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> - `CloudPakForIntegrationDisasterRecovery` <br> <br> **Note:** `CloudPakForIntegrationDisasterRecovery` is only applicable to {{site.data.reuse.es_name}}. For more information, see [disaster recovery licensing](#disaster-recovery-licensing). | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.3 Full <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.3?topic=planning-licensing){:target="_blank"}. | [**L-SJZL-NMUUCT**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-SJZL-NMUUCT){:target="_blank"} | - {{site.data.reuse.es_name}} 12.2.0 to 12.3.1 <br> <br> - {{site.data.reuse.eem_name}} 11.7.0 to 11.7.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br>  | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.3 Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.3?topic=planning-licensing){:target="_blank"}. | [**L-JNME-56SJTB**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-JNME-56SJTB){:target="_blank"} | - {{site.data.reuse.es_name}} 12.2.0 to 12.3.1 <br> <br> - {{site.data.reuse.eem_name}} 11.7.0 to 11.7.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.3 API Calls <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.3?topic=planning-licensing){:target="_blank"}. | [**L-YPZT-N6DZVW**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-YPZT-N6DZVW){:target="_blank"} | <br> <br> - {{site.data.reuse.eem_name}} 11.7.0 to 11.7.4|   -`CloudPakForIntegrationProduction` | `MONTHLY_API_CALL` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}. <br> <br> Setting this metric and the related license ID configures the usage-based license. <br> <br> **Note:** For more information about what is charged when using the `MONTHLY_API_CALL` license reporting metric with {{site.data.reuse.eem_name}}, see [the {{site.data.reuse.eem_name}} usage-based pricing example]({{ 'eem/installing/planning/#example-deployment-usage-based-pricing' | relative_url }}).
{{site.data.reuse.cp4i}} 16.1.2 Full <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.2?topic=planning-licensing){:target="_blank"}. | [**L-CYPF-CRPF3H**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-CYPF-CRPF3H){:target="_blank"} | - {{site.data.reuse.es_name}} 11.8.0 to 12.1.0 <br> <br> - {{site.data.reuse.eem_name}} 11.6.0 to 11.6.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br>  | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.2 Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.2?topic=planning-licensing){:target="_blank"}. | [**L-MQQP-KBWMYE**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-MQQP-KBWMYE){:target="_blank"} | - {{site.data.reuse.es_name}} 11.8.0 to 12.1.0 <br> <br> - {{site.data.reuse.eem_name}} 11.6.0 to 11.6.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.2 API Calls <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.2?topic=planning-licensing){:target="_blank"}. | [**L-JVUW-LSTB9R**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-JVUW-LSTB9R){:target="_blank"} | <br> <br> - {{site.data.reuse.eem_name}} 11.6.0 to 11.6.4|   -`CloudPakForIntegrationProduction` | `MONTHLY_API_CALL` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}. <br> <br> Setting this metric and the related license ID configures the usage-based license. <br> <br> **Note:** For more information about what is charged when using the `MONTHLY_API_CALL` license reporting metric with {{site.data.reuse.eem_name}}, see [the {{site.data.reuse.eem_name}} usage-based pricing example]({{ 'eem/installing/planning/#example-deployment-usage-based-pricing' | relative_url }}).
{{site.data.reuse.cp4i}} 16.1.1 Full <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.1?topic=planning-licensing){:target="_blank"}. | [**L-QYVA-B365MB**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-QYVA-B365MB){:target="_blank"} | - {{site.data.reuse.es_name}} 11.5.0 to 11.7.0 <br> <br> - {{site.data.reuse.eem_name}} 11.4.0 to 11.5.1 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> **Note:** The `CloudPakForIntegrationDevelopment` is available for {{site.data.reuse.es_name}} 11.5.1 and {{site.data.reuse.eem_name}} 11.4.0, and all later versions.  | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.1 Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.1?topic=planning-licensing){:target="_blank"}. | [**L-JVML-UFQVM4**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-JVML-UFQVM4){:target="_blank"} | - {{site.data.reuse.es_name}} 11.5.0 to 11.7.0 <br> <br> - {{site.data.reuse.eem_name}} 11.4.0 to 11.5.1  | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> **Note:** The `CloudPakForIntegrationDevelopment` is available for {{site.data.reuse.es_name}} 11.5.1 and {{site.data.reuse.eem_name}} 11.4.0, and all later versions. | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.1 API Calls <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.1?topic=planning-licensing){:target="_blank"}. | [**L-LPSD-FFAGXK**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-LPSD-FFAGXK){:target="_blank"} | <br> <br> - {{site.data.reuse.eem_name}} 11.4.0 to 11.5.1 |   -`CloudPakForIntegrationProduction` | `MONTHLY_API_CALL` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}. <br> <br> Setting this metric and the related license ID configures the usage-based license. <br> <br> **Note:** For more information about what is charged when using the `MONTHLY_API_CALL` license reporting metric with {{site.data.reuse.eem_name}}, see [the {{site.data.reuse.eem_name}} usage-based pricing example]({{ 'eem/installing/planning/#example-deployment-usage-based-pricing' | relative_url }}).
{{site.data.reuse.cp4i}} 16.1.0 Full <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.0?topic=planning-licensing){:target="_blank"}. | [**L-JTPV-KYG8TF**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-JTPV-KYG8TF){:target="_blank"} | - {{site.data.reuse.es_name}} 11.4.0 to 12.3.1 <br> <br> - {{site.data.reuse.eem_name}} 11.2.0 to 11.7.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> **Note:** The `CloudPakForIntegrationDevelopment` is available for {{site.data.reuse.es_name}} 11.5.1 and {{site.data.reuse.eem_name}} 11.4.0, and all later versions.  | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.0 Reserved <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.0?topic=planning-licensing){:target="_blank"}. | [**L-BMSF-5YDSLR**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-BMSF-5YDSLR){:target="_blank"} | - {{site.data.reuse.es_name}} 11.4.0 to 12.3.1 <br> <br> - {{site.data.reuse.eem_name}} 11.2.0 to 11.7.4 | -`CloudPakForIntegrationNonProduction`  <br> <br> -`CloudPakForIntegrationProduction` <br> <br> - `CloudPakForIntegrationDevelopment` <br> <br> **Note:** The `CloudPakForIntegrationDevelopment` is available for {{site.data.reuse.es_name}} 11.5.1 and {{site.data.reuse.eem_name}} 11.4.0, and all later versions. | `VIRTUAL_PROCESSOR_CORE` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}.
{{site.data.reuse.cp4i}} 16.1.0 API Calls <br> <br> For more information, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/16.1.0?topic=planning-licensing){:target="_blank"}. | [**L-FTGN-WUM5C5**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-FTGN-WUM5C5){:target="_blank"} | <br> <br> - {{site.data.reuse.eem_name}} 11.2.0 to 11.7.4 | -`CloudPakForIntegrationProduction` | `MONTHLY_API_CALL` <br><br> **Note:** Only an option for {{site.data.reuse.eem_name}}. <br> <br> Setting this metric and the related license ID configures the usage-based license. <br> <br> **Note:** For more information about what is charged when using the `MONTHLY_API_CALL` license reporting metric with {{site.data.reuse.eem_name}}, see [the {{site.data.reuse.eem_name}} usage-based pricing example]({{ 'eem/installing/planning/#example-deployment-usage-based-pricing' | relative_url }}).



**Note:** For information about licenses for {{site.data.reuse.es_name}} 11.1.x and earlier, see the [previous licenses for {{site.data.reuse.es_name}} only]({{ '/support/licensing/es-111earlier/' | relative_url }}).

### {{site.data.reuse.ep_name}} add-on for {{site.data.reuse.cp4i}}


| Program   | Included capabilities  | License ID (`spec.license.license`) | License use (`spec.license.use`) | 
----------|------------------------|-----------------------------------------|--------------------------------------|
{{site.data.reuse.cp4i}} Event Processing Add-on <br> <br> | {{site.data.reuse.ep_name}} 1.4.0 and later <br> <br> | [**L-XZZF-LG77F4**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-XZZF-LG77F4){:target="_blank"} |  -`CloudPakForIntegrationNonProduction` <br> <br> -`CloudPakForIntegrationProduction`  <br> <br> - `CloudPakForIntegrationDevelopment`  |
{{site.data.reuse.cp4i}} Event Processing Add-on <br> <br> | {{site.data.reuse.ep_name}} 1.2.2 to 1.3.2 <br> <br> | [**L-LZUJ-BAKE2S**](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?popup=Y&li_formnum=L-LZUJ-BAKE2S){:target="_blank"} |  -`CloudPakForIntegrationNonProduction` <br> <br> -`CloudPakForIntegrationProduction`  <br> <br> - `CloudPakForIntegrationDevelopment`  |


## Chargeable containers

The following table lists the chargeable containers within each {{site.data.reuse.ea_long}} capability, including the container pod names for each in brackets. You can also find the list of chargeable containers documented in the product license (see links to [license IDs](#available-licenses) earlier).

All other containers that might form part of the deployment are supported, and do not require additional licenses. 

{{site.data.reuse.es_name}} capability | {{site.data.reuse.eem_name}} capability | {{site.data.reuse.ep_name}} capability|
---------------|----------------------------|---
- Kafka brokers (`kafka`) <br> - Geo-Replicator nodes (`georep`) <br> - MirrorMaker 2.0 nodes (`mirrormaker2`)  <br> - Kafka Connect nodes hosted by Event Automation (`connect`) | - Event Manager (`manager`) <br> - Event Gateway (`egw`) | Flink Job Manager and Flink Task Manager (`flink-main-container`) <br> <br> **Note:** For more information about chargeable containers for Flink, see [guidance about Flink samples]({{ '/ep/installing/planning/#flink-sample-deployments' | relative_url }}).


## Calculating licenses required

Licensing is based on a Virtual Processing Cores (VPC) metric. To use any capability within {{site.data.reuse.ea_short}}, you must have sufficient licenses for the CPUs that the [chargeable containers](#chargeable-containers) have access to (this is the CPU limit setting for these containers). Therefore, the license requirement is calculated by adding up the CPU limit values for all the chargeable containers in your deployment. 

The **chargeable cores** for a deployment depend on the chargeable containers deployed and the resource limits specified on those containers. To understand what you will be charged for, find all your chargeable containers, and add up all the CPU limits for those containers to get the chargeable cores value.

For example, the [Production 3 brokers]({{ '/es/installing/planning/#example-deployment-production-3-brokers' | relative_url }}) sample deployment for {{site.data.reuse.es_name}} uses the setting of `spec.strimziOverrides.kafka.resources.limits.cpu: 2000m` for the CPU limit, which corresponds to 2 chargeable cores per Kakfa container, and there are 3 Kafka containers deployed, so this deployment has 3x2, or 6 chargeable cores.

**Note:** This is an example based purely on the sample configuration. The chargeable cores for your deployment will depend on the configuration you specify. You must use the IBM License Service to track and [report on license usage](#generating-audit-reports).

When deploying {{site.data.reuse.ea_short}}, you require sufficient {{site.data.reuse.ea_short}} VPCs for the number of chargeable cores in your deployment. There are separate production and non-production licenses depending on the intended use of your deployment. 

If you are deploying {{site.data.reuse.es_name}} or {{site.data.reuse.eem_name}} as part of {{site.data.reuse.cp4i}}, see the following section about [how licenses and ratios](#licensing-event-streams-and-event-endpoint-management-within-ibm-cloud-pak-for-integration) are applied.

### Licensing {{site.data.reuse.es_name}} and {{site.data.reuse.eem_name}} within {{site.data.reuse.cp4i}}

The {{site.data.reuse.es_name}} and {{site.data.reuse.eem_name}} capabilities are also included in {{site.data.reuse.cp4i}}.

{{site.data.reuse.cp4i}} has a ratio table with a 1:1 ratio for production deployments, and a 2:1 ratio for non-production and [disaster recovery](#disaster-recovery-licensing) deployments.

For example, if your production deployment consists of 12 chargeable cores, this uses the 1:1 ratio and you would require 12 {{site.data.reuse.cp4i}} VPCs. If you have a non-production deployment with 6 chargeable cores, this uses the 2:1 ratio, and you would require 3 {{site.data.reuse.cp4i}} VPCs for this deployment.

<!--
### Licensing {{site.data.reuse.es_name}}, {{site.data.reuse.eem_name}}, and {{site.data.reuse.ep_name}} within {{site.data.reuse.ipaas_name}}

The {{site.data.reuse.es_name}}, {{site.data.reuse.eem_name}}, and {{site.data.reuse.ep_name}} capabilities are also included in {{site.data.reuse.ipaas_name}}.

{{site.data.reuse.ipaas_name}} uses Resource Units (RU) as its licensing metric, with different consumption rates for production, non-production, and [disaster recovery](#disaster-recovery-licensing) deployments. See the [license table](#ibm-webmethods-hybrid-integration-license-information) for the applicable License IDs, and refer to the license information page for details about how RUs are calculated and consumed.
-->

### Licensing for {{site.data.reuse.es_name}} disaster recovery cluster
{: #disaster-recovery-licensing}

Disaster recovery licensing is available in {{site.data.reuse.es_name}} 12.3.0 and later, when deployed with the correct {{site.data.reuse.cp4i}} license. See the [{{site.data.reuse.cp4i}} license table](#ibm-cloud-pak-for-integration-license-information) for disaster recovery-enabled licenses that include the `CloudPakForIntegrationDisasterRecovery` license use option. Disaster recovery instances use a 2:1 ratio, where 2 VPCs in the disaster recovery instance count as 1 VPC for licensing purposes.

For example, if you have a disaster recovery instance with 12 chargeable cores, the disaster recovery instance uses the 2:1 ratio, and you would require 6 {{site.data.reuse.cp4i}} VPCs for the disaster recovery instance.

To create a disaster recovery instance identical to your production instance, you can copy the configuration you created for your production instance, and change the license configuration to add a license that includes the `CloudPakForIntegrationDisasterRecovery` option for [license use](#ibm-cloud-pak-for-integration-license-information).

**Important:** Disaster recovery licensing applies only to one-way disaster recovery scenarios and has the following restrictions:

- During normal operation, no producers, consumers, or Kafka Connect connectors can connect to the disaster recovery instance.
- During normal operation, only MirrorMaker 2.0 can connect to the disaster recovery instance for one-way replication.
- If the production instance becomes unavailable, producers, consumers, and connectors can temporarily connect to the disaster recovery instance until the production instance is restored.
- The 2:1 licensing ratio applies to the containers of Kafka brokers and MirrorMaker 2.0 nodes running in the disaster recovery instance.

<!--
Disaster recovery licensing is available when deployed with the correct license:

- For **{{site.data.reuse.cp4i}}**, see the [license table](#ibm-cloud-pak-for-integration-license-information) for disaster recovery-enabled licenses that include the `CloudPakForIntegrationDisasterRecovery` license use option. Disaster recovery instances use a 2:1 ratio, where 2 VPCs in the disaster recovery instance count as 1 VPC for licensing purposes.

- For **{{site.data.reuse.ipaas_name}}**, see the [license table](#ibm-webmethods-hybrid-integration-license-information) for disaster recovery-enabled licenses that include the `WebMethodsHybridIntegrationDisasterRecovery` license use option. Disaster recovery instances use a 1:6 ratio, where you consume 6 {{site.data.reuse.ipaas_name}} RUs for 1 {{site.data.reuse.es_name}} VPC.

**Examples:**

- If you have an {{site.data.reuse.cp4i}} disaster recovery instance with 12 chargeable cores, the disaster recovery instance uses a 2:1 ratio, and you would require 6 {{site.data.reuse.cp4i}} VPCs.
- If you have an {{site.data.reuse.ipaas_name}} disaster recovery instance with 12 chargeable cores, the disaster recovery instance uses a 1:6 ratio, and you would require 2 {{site.data.reuse.ipaas_name}} RUs.

To create a disaster recovery instance identical to your production instance, you can copy the configuration you created for your production instance, and change the license configuration to use the appropriate disaster recovery license use option from the [{{site.data.reuse.cp4i}} license table](#ibm-cloud-pak-for-integration-license-information) or [{{site.data.reuse.ipaas_name}} license table](#ibm-webmethods-hybrid-integration-license-information).

**Important:** Disaster recovery licensing applies only to one-way disaster recovery scenarios and has the following restrictions:

- During normal operation, no producers, consumers, or Kafka Connect connectors can connect to the disaster recovery instance.
- During normal operation, only MirrorMaker 2.0 can connect to the disaster recovery instance for one-way replication.
- If the production instance becomes unavailable, producers, consumers, and connectors can temporarily connect to the disaster recovery instance until the production instance is restored.
- The licensing ratio applies to the containers of Kafka brokers and MirrorMaker 2.0 nodes running in the disaster recovery instance.
-->

For more information about disaster recovery topologies and configuration, see [configuring disaster recovery topologies]({{ 'es/installing/disaster-recovery' | relative_url }}).

### Licensing {{site.data.reuse.ep_name}} add-on for {{site.data.reuse.cp4i}}

![Event Processing 1.2.2 icon]({{ 'images' | relative_url }}/1.2.2.svg "In Event Processing 1.2.2 and later.") The {{site.data.reuse.ep_name}} capability can also be used as an add-on with {{site.data.reuse.cp4i}}. 

License entitlement for OpenShift is provided as 3:1 with the number of {{site.data.reuse.ep_name}} VPCs that you have license for. This means that you get 3 cores of entitled OpenShift for each VPC of {{site.data.reuse.ep_name}} that you have a license for.

**Note:** The OpenShift entitlement provided as part of the {{site.data.reuse.ep_name}} add-on is the same restricted OpenShift entitlement as the one that comes with {{site.data.reuse.cp4i}}, and therefore these entitlements can be combined.


## Tracking license usage

The license usage of {{site.data.reuse.ea_short}} capabilities is tracked by the IBM License Service, which tracks the licensed containers and measures their resource usage. 

The License Service provides useful features for managing virtualized environments and measuring license utilization. The service discovers the software that is installed in your infrastructure, helps you to analyze the consumption data, and allows you to generate audit reports. Each report provides you with different information about your infrastructure, for example, the computer groups, software installations, and the content of your software catalog.

By default, every License Service audit report presents data from the previous 90 days. You can customize the type and amount of information that is displayed in a report by using filters, and save your personal settings for future use. You can also export the reports to .csv or .pdf formats, and schedule report emails so that specified recipients are notified when important events occur.

### Installing the service

You must install and run the License Service on all clusters where you install {{site.data.reuse.ea_short}} capabilities. Ensure you install the License Service as follows depending on your environment and license:
- If you are running {{site.data.reuse.ea_short}} capabilties as stand-alone containerized software, see the information about [installing the service for stand-alone software](https://www.ibm.com/docs/en/cloud-paks/foundational-services/4.13.0?topic=service-installing-license){:target="_blank"}.
- If you are running {{site.data.reuse.ea_short}} capabilties as part of {{site.data.reuse.cp4i}} on {{site.data.reuse.openshift_short}} with {{site.data.reuse.icpfs}}, see the [{{site.data.reuse.cp4i}} documentation](https://www.ibm.com/docs/en/cloud-paks/cp-integration/2023.4?topic=administering-deploying-license-service){:target="_blank"}.
- If you are not on OpenShift and do not have {{site.data.reuse.fs}}, see the [{{site.data.reuse.icpfs}} documentation](https://www.ibm.com/docs/en/cloud-paks/foundational-services/4.13.0?topic=registry-installing-license-service-kubernetes-cluster){:target="_blank"}.

#### Additional steps for usage-based license

**Important:** If you are planning to install {{site.data.reuse.eem_name}} with a usage-based license, in addition to installing the License Service, ensure you also copy the secrets created by the service before creating the {{site.data.reuse.eem_name}} instance.

To copy the secrets:

1. Validate that you have a running instance of `IBMLicensing`
2. Copy the secrets created by the service. The secrets will be used when creating an {{site.data.reuse.eem_name}} instance.
   
   Copy `ibm-license-service-cert` and `ibm-licensing-upload-token` to the namespace where you are planning to create the {{site.data.reuse.eem_name}} instance.

   To copy `ibm-license-service-cert`:

   ```shell
   oc get secret --namespace=ibm-common-services ibm-license-service-cert -o=jsonpath='{.data.tls\.crt}' | base64 --decode > <path>/tls.crt

   oc get secret --namespace=ibm-common-services ibm-license-service-cert -o=jsonpath='{.data.tls\.key}' | base64 --decode > <path>/tls.key

   oc create secret --namespace=<your-namespace> tls ibm-license-service-cert --cert=<path>/tls.crt --key=<path>/tls.key
   ```

   To copy `ibm-licensing-upload-token`:
   
   ```shell
   oc get secret --namespace=ibm-common-services ibm-licensing-upload-token -o yaml | sed 's/namespace: .*/namespace: <your-namespace>/' | oc apply -f -
   ```

### Generating audit reports

License usage reports can be generated on a per cluster basis as described in the [foundational services documentation](https://www.ibm.com/docs/en/cloud-paks/foundational-services/4.13.0?topic=service-license-usage-metering-reporting){:target="_blank"}.

It is recommended to generate reports on a monthly basis and adhere to the requirements for container licensing as described on [passport advantage](https://www.ibm.com/software/passportadvantage/containerlicenses.html){:target="_blank"}.

For more information about container licensing, see the [container licensing FAQs](https://www.ibm.com/software/passportadvantage/containerfaqov.html){:target="_blank"}.


The license usage information can be viewed by [obtaining an API token](https://www.ibm.com/docs/en/cloud-paks/foundational-services/4.13.0?topic=authentication-license-service-api-token#obtaining){:target="_blank"} that is required to make the API calls to retrieve license usage data, and then accessing provided [APIs](https://www.ibm.com/docs/en/cloud-paks/foundational-services/4.13.0?topic=pcfls-apis){:target="_blank"} for retrieving the license usage data.

There are 3 APIs that can be viewed:
1. **Snapshot (last 30 days)** This provides audit level information in a .zip file and is a superset of the other reports.
2. **Products report (last 30 days)** This shows the VPC usage for all products that are deployed in {{site.data.reuse.cp4i}}, for example:
```shell
[{"name":"{{site.data.reuse.cp4i}}","id":"c8b82d189e7545f0892db9ef2731b90d","metricPeakDate":"2020-06-10","metricQuantity":3,"metricName":"VIRTUAL_PROCESSOR_CORE"}]
```
In this example, the `metricQuantity` is 3 indicating that the peak VPC usage is 3.
3. **Bundled products report (last 30 days)** This shows the breakdown of bundled products that are included in IBM Cloud Paks that are deployed on a cluster with the highest VPC usage within the requested period. The following example shows for {{site.data.reuse.es_name}} the peak number of VPCs in use, the conversion ratio and the number of licenses used:
```shell
[{"productName":"Event Streams for Non Production","productId":"<product_id>","cloudpakId":"<cloudpak_id>","metricName":"VIRTUAL_PROCESSOR_CORE","metricPeakDate":"2020-06-10","metricMeasuredQuantity":6,"metricConversion":"2:1","metricConvertedQuantity":3}]
```
In this example, the `productName` shows the license metrics for a `Event Streams for Non Production` deployment. The `metricMeasuredQuantity` is 6 VPCs, the `metricConversion` is 2:1 and `metricConvertedQuantity` is 3 VPCs so the license usage is 3.

**Note:** The `metricMeasuredQuantity` is the peak number of VPCs used over the timeframe. If a capability instance (for example, {{site.data.reuse.es_name}}) is deleted and a new instance installed, then the quantity will be the maximum used at any one time.


### License usage for multiple instances

If there are multiple production or non-production installations in a cluster, then the API will show the total peak VPC usage for all production or non-production instances in that cluster. For example, if you have 2 production instances of {{site.data.reuse.es_name}} where each instance has 3 Kafka brokers that each use 2 VPCs, then the total peak usage is 12 VPCs which converts to 12 licenses.

If there are production and non-production {{site.data.reuse.es_name}} instances installed in the cluster, then the `metricConvertedQuantity` under `Event Streams` and `Event Streams for Non Production` will need to be added to determine the total license usage. For example:

```shell
[{"productName":"Event Streams for Non Production","productId":"<product_id>","cloudpakId":"<cloudpak_id>","metricName":"VIRTUAL_PROCESSOR_CORE","metricPeakDate":"2020-06-10","metricMeasuredQuantity":6,"metricConversion":"2:1","metricConvertedQuantity":3},{"productName":"Event Streams","productId":"<product_id>","cloudpakId":"<cloudpak_id>","metricName":"VIRTUAL_PROCESSOR_CORE","metricPeakDate":"2020-06-11","metricMeasuredQuantity":8,"metricConversion":"1:1","metricConvertedQuantity":8}]
```

In this example there are {{site.data.reuse.es_name}} installations for non-production and for production. The non-production usage is 6 VPCs which converts to 3 licenses. The production usage is 8 VPCs which converts to 8 licenses. Therefore the total license usage is 11.

### License usage examples

To work out the licenses required for a deployment, you can use the sample configurations provided for each capability, and use the "chargeable cores" values to help you calculate the required licenses based on the guidance in [calculating licenses required](#calculating-licenses-required). This can provide you with examples of license usage for deployments.

See the planning sections for information about chargeable cores for each sample:

- [{{site.data.reuse.es_name}} samples]({{ '/es/installing/planning/#sample-deployments' | relative_url }})
- [{{site.data.reuse.eem_name}} samples]({{ '/eem/installing/planning/#sample-deployments-for-event-endpoint-management' | relative_url }})
- [{{site.data.reuse.egw}} samples]({{ '/eem/installing/planning/#sample-deployments-for-event-gateway' | relative_url }})
- [{{site.data.reuse.ep_name}} samples]({{ '/ep/installing/planning/#event-processing-sample-deployments' | relative_url }})
- [Flink samples]({{ '/ep/installing/planning/#flink-sample-deployments' | relative_url }})

**Note:** The chargeable cores for your deployment will depend on the configuration you specify. If you change the chargeable core values, you will require additional licenses.

## Usage metrics
{: #usage-metrics}

To improve product features and performance, {{site.data.reuse.ea_long}} collects data about the usage of deployments by default.

Data collection starts when you deploy any of the {{site.data.reuse.ea_short}} capabilities with one of the following licenses out of all [available licenses](#available-licenses):
- {{site.data.reuse.ea_short}} 1.2.0.0 and later
- {{site.data.reuse.cp4i}} 16.1.2 and later

The data collected is sent from your Kubernetes cluster to `https://api.segment.io/`, and includes configuration details of instances and product usage information.

### Disabling usage metrics

You can disable usage metrics by creating a ConfigMap in the namespace where the operator for your {{site.data.reuse.ea_short}} capability is installed.

In the target namespace, create the following ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ibm-integration-usage-metrics
data:
  reportUsageMetrics: "false"
```