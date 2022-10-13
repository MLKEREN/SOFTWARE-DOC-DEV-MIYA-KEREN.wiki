SECURITY ENRICHMENT `{ text: "starting my server now", place: "israel", person: "oded", resourceId: "i12345" }`

Coralogix allows you to automatically discover threats on your web servers by enriching your logs with the most updated IP blacklists.  Simply define your IP JSON key and we'll track its values to identify suspicious activity.

GEO ENRICHMENT

Coralogix allows you to enrich your logs with location data by automatically converting IPs to Geo-points which can used to agrregate logs by location and create map visualizations in Kibana
To get started, add the JSON key that contains the IPs you want to convert into the list below. 


**AWS RESOURCE ENRICHMENT**

Coralogix allows you to enrich your logs with the data from a chosen AWS resource.
The feature enriches every log that contains a particular `resourceId`, associated with the metadata of a chosen AWS resource.
To get started, define the chosen `resourceId` and the AWS resource type.  

Sample log before enrichment:

`{ text: "starting my server now", place: "usa", person: "sam", resourceId: "i12345" }`

AWS enrichment:

`{ resourceId: "i12345", tag_a: "a", tag_b: "b" }`

Sample log after enrichment:

`{ text: "starting my server now", place: "usa", person: "sam", resourceId: "i12345", tag_a: "a", tag_b: "b" }`