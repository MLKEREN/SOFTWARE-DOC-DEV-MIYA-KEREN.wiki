Logstash
**Supported OS Linux Windows**

Overview
Get logs and metrics from Logstash in real time to:

* Visualize and monitor Logstash states.
* Be notified about Logstash events.

Benefits
Benefit from Logstash by:

* Enjoying easy configuration
* Enjoying endless possibilities to filter and transform data


- Upside: The easiest one to configure.  Lots of different inputs, filters that can transform and alter event in any possible way.  Add info. Change fields. Enrich information.
- Downside: Requires more horsepower to ship and process logs, because written in Java and Ruby.

Integrationv1.1.0
[DOCS](https://docs.datadoghq.com/)>[INTEGRATIONS](https://docs.datadoghq.com/integrations/)>[LOGSTASH](https://docs.datadoghq.com/integrations/logstash/#)
[Overview](https://docs.datadoghq.com/integrations/logstash/#overview)
Get metrics from Logstash service in real time to:

Visualize and monitor Logstash states.
Be notified about Logstash events.
[Setup](https://docs.datadoghq.com/integrations/logstash/#setup)
The Logstash check is not included in the [Datadog Agent](https://app.datadoghq.com/account/settings#agent) package, so you need to install it.

[Installation](https://docs.datadoghq.com/integrations/logstash/#installation)
For Agent v7.21+ / v6.21+, follow the instructions below to install the Logstash check on your host. See [Use Community Integrations](https://docs.datadoghq.com/agent/guide/use-community-integrations/) to install with the Docker Agent or earlier versions of the Agent.

Run the following command to install the Agent integration:

datadog-agent integration install -t datadog-logstash==<INTEGRATION_VERSION>
Configure your integration similar to core [integrations](https://docs.datadoghq.com/getting_started/integrations/).

[Configuration](https://docs.datadoghq.com/integrations/logstash/#configuration)