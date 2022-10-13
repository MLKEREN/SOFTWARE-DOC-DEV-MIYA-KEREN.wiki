SECURITY ENRICHMENT 

Coralogix allows you to automatically discover threats on your web servers by enriching your logs with the most updated IP blacklists.  Simply define your IP JSON key and we'll track its values to identify suspicious activity.

GEO ENRICHMENT

Coralogix allows you to enrich your logs with location data by automatically converting IPs to Geo-points which can used to agrregate logs by location and create map visualizations in Kibana
To get started, add the JSON key that contains the IPs you want to convert into the list below. 

**AWS RESOURCE ENRICHMENT**

Coralogix allows you to enrich your logs with the data from a chosen AWS resource. 
The feature enriches every log that contains an i.d. associated with the metadata of a chosen AWS resource.
To get started, define the chosen i.d. (“for example: XXX i.d.”) and AWS resource type (for ex: "machine_id").

machine_id: “XXX i.d.”
.
בגדול הפיטשר מאפשר לבחור איזשהו שדה מתוך הלוג ואיזשהו aws resource type.
והפיטשר ידע איך להעשיר כל לוג שמכיל את השדה הזה עם כל הmetadata של אותו resource שנבחר מaws (edited) 
[4:25](https://coralogix-dev.slack.com/archives/C046PVB290Q/p1665494745583399)
בפיטשר הזה להבדיל geo enrichment צריך לבחור שני דברים
הראשון זה  השדה של הלוג
והשני זה הסוג של הresource