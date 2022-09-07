## Integrations Page

All integrations should be built based on the new structure appears below. The goal is to automate the behavior to fit any platform and any CI/CD solution in order to make it ready to use OOTB. 

**<Integration name>** - the name of the integration

**Supported OS:** linux | windows | macos

**About** - Description of the suggested integration

**Benefits** - What are the benefits of using this integration in Coralogix

**Pricing/Benchmark** - The amount of expected resources (translated to cost) the expected deployment should cost

**Prerequisites** - ****Information required before we start

**Configuration** 

**Supported deployments: each of those deployments need to be created**

- **cloud:** terraform | AWS cf | Azure rm | GCP dm
- **containers:** docker | kubernetes
- **serverless:** lambda
- **virtual machine:** OVA | packer

**Validation**

- validate metrics to compare input/outputs
- validate configuration, including supported images
- send demo traffic

**Troubleshooting**

**Dashboard, Rules, Alerts (Versioned)**

**Demo** **(Optional)** - ****instrumentation examples 