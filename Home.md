# ****Connectathon Quickstart****

## **How to run the cqf-ruler:**

The CQF Ruler is packaged with an embedded Jetty server, which can be easily started using the  [ Maven Jetty plugin](https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html). The simplest example of spinning up the Jetty server can be done with the following command:

`mvn jetty:run`

After running that command the CQF Ruler will be available at the default endpoint: 

`http://localhost:8080/cqf-ruler`

You can change the port with the jetty.http.port property:

`mvn -Djetty.http.port=8081 jetty:run`

It is possible to customize the endpoint using the protocolAndHost maven property:

`mvn -DprotocolAndHost=http://measure.eval.kanvix.com jetty:run`




## **How to post Measure Content for CMS165:**

You first will need to get the measures JSON file:

[Connectathon-resources-fhir3-measure-measureexm65-FHIR.json ](https://github.com/DBCG/connectathon/blob/master/resources/fhir3/measure/measure-exm165-FHIR.json)

Once you have that, copy and paste it into your API then run the following request URl,

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm165-FHIR3`



## **How to post Library Content for CMS165:**

You will first need the library JSON file: 

[Connectathon-resources-fhir3-library-library-exm165-FHIR3.json](https://github.com/DBCG/connectathon/blob/master/resources/fhir3/library/library-exm165-FHIR3.json)

After you copy this JSON file over to your API, you will need to run the following URL Request: 

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Library/library-exm165-FHIR3`

## **How to post Patient Data for CMS165:**

To Post the Patients data you will need the JSON files for the Bundle:

[Connectathon-tests-fhir3-EXM165-cms165-data.json](https://github.com/DBCG/connectathon/blob/master/tests/fhir3/EXM165/cms165-data.json)

Once you have that, copy it over to your API, then run the following Request URL: 

`Post: http://localhost:8080/cqf-ruler/baseDstu3`



## **How to Evaluate CMS165:**

Once you have the all 3 Contents loaded (Measure, Bundle and Library) you will need to evaluate the measure. To do that you will need to run the following URL request in your API: 

`GET: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm165-FHIR/$evaluate-measure?patient=Patient-1&periodStart=2018-01-01&periodEnd=2018-12-31`
