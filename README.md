# Dataspaces

Documentation for the dataspaces used in the NeMo.bil project

## DLR Dataspace

https://vision-x-dataspace.base-x-ecosystem.org/#/dashboard

For credentails please contact @unru-jo

### Connector

There are 2 connectors used for the NeMo.bil project.

The first connector is a HttpData Connector called nemobil-provider. It runs on servers provided by DLR and has access to data sources provided by DLR.

The second connector is a HttpData Connector called nemobil-consumer. It runs on the servers provided by FIWARE (Hypertegrity).

The first connector provides the data, whereas the second connector consumes the data and forwards it to the Context Broker.

### Data 

Right now, the following data is used:

* [WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md)

  * Shows the current observed weather in Paderborn. Updates every 3 hours.

* [WeatherForecast](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherForecast/doc/spec.md)

  * Shows the weather forecast for Paderborn. Updates every 3 hours.

* [RestrictedTrafficArea](https://github.com/smart-data-models/dataModel.Transportation/blob/master/RestrictedTrafficArea/doc/spec.md)

  * Returns active traffic restrictions and road closures affecting specific road segments, including restriction details, affected locations, and validity periods. This data can be used for route planning and traffic management.

* [EVChargingStation](https://github.com/smart-data-models/dataModel.Transportation/blob/master/EVChargingStation/doc/spec.md)

  * Returns electric vehicle charging stations along German motorways, including location and charging infrastructure information. Useful for EV route planning and charging availability services.

* [ParkingSite](https://github.com/smart-data-models/dataModel.Parking/blob/master/ParkingSite/doc/spec.md)

  * Returns motorway rest areas and service locations that can be used for trip planning, driver assistance, and logistics applications.

* [CityWork](https://github.com/smart-data-models/dataModel.Transportation/blob/master/CityWork/doc/spec.md)

  * Returns information about active roadworks and construction activities that may impact traffic flow, accessibility, or travel times. This data can be used to improve route calculations and traffic awareness.

* [Alert](https://github.com/smart-data-models/dataModel.Alert/blob/master/Alert/doc/spec.md)

  * Returns current traffic warnings, incidents, hazards, and other traffic-related events affecting motorway traffic. Useful for traffic monitoring, routing, and traveler information services.


## Mobility Dataspace (MDS)

https://portal.mobility-dataspace.eu/home

For credentails please contact @unru-jo

### Connector

There is a connector as a service (CaaS) running in the MDS for the NeMo.bil project administrated by the DLR.

### Data

Right now the following data can be accessed:
 - [data.mds.localHazardInformation.tjtail_T](https://connector-mds-prod.edc.aws.bmw.cloud/api/dsp/2025-1)
   - Dataset for the 'Dangerous Slowdown' provided by BMW AG. Each event is generated out of respective vehicle signals (e.g. dynamic stabilization control (DSC)) in a completely anonymized way. The position information given consists of up to three consecutive points sorted by time, only one point has a timestamp, that is rounded to 5 minutes. The events are provided for the geographic rectangle given by northLatitude = 71.5, southLatitude = 34.5, eastLongitude = 65.0, westLongitude = -11.0 . The dataset contains events of the last 30 minutes and gets updated every 5 minutes. Please note that the datasets are deactivated between von 7 pm - 6 am CEST and during the weekend.


# Finanziert von der Europäischen Union – NextGenerationEU
![Finanziert von der Europäischen Union – NextGenerationEU](images/ForderlogoDE.jpg)

# Funded by the European Union – NextGenerationEU
![Funded by the European Union – NextGenerationEU](images/ForderlogoEN.jpg)
