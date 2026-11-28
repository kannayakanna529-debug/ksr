# Scientific methodology and limitations

## Outdoor air quality

Air-quality values are sourced from Open-Meteo's Air Quality API, which provides CAMS model data. They are modelled grid estimates, not direct CPCB monitoring-station measurements. The requested location is geocoded and may map to a grid cell some distance away. The response includes the provider timestamp and a modelling disclaimer.

The application applies CPCB pollutant concentration breakpoint bands to available pollutant averages and takes the maximum valid sub-index. It requires at least three valid pollutant sub-indices, including PM2.5 or PM10. PM2.5, PM10, NO2 and SO2 use up to 24 trailing hourly model values; CO and O3 use up to 8. CO is converted from µg/m³ to mg/m³ before applying its bands. This does not make the output an official CPCB AQI: source model, temporal averaging, validation and regulatory station procedures differ.

## Transport emissions

The transport calculator estimates direct tailpipe CO2 from vehicle-kilometre factors: two-wheeler 29, auto/three-wheeler 78, private car 140, and bus 788 g CO2/vehicle-km. Passenger allocation divides by the user-selected or default occupancy. It excludes vehicle manufacture, fuel supply chain and other lifecycle sources; it is not lifecycle CO2e. Walking/cycling are zero direct tailpipe emissions in this accounting boundary.

The factor provenance recorded in the project is India EV Digest 2023, citing CPCB/MoHUA appraisal material. Regional fleet, fuel, vehicle age, driving cycle, occupancy and load can materially change real emissions. Travel cost comparisons use user-entered spending, not a fuel-price model.

## Household scope

This release does not implement a full household energy-emissions model, tariff-based electricity bill model, grid-factor selector, or measured indoor exposure model. The 3D/isometric graphic is schematic and visualises the transport scenario; it is not a geospatial emissions inventory or sensor display. AQI is not personal exposure, exposure is not inhaled dose, and general recommendations are not medical advice.

## Sources recorded by the project

- Central Pollution Control Board, *About National Air Quality Index*: https://app.cpcbccr.com/ccr_docs/About_AQI.pdf
- Open-Meteo, Air Quality API documentation: https://open-meteo.com/en/docs/air-quality-api
- India EV Digest 2023 (PIB-hosted document): https://static.pib.gov.in/WriteReadData/specificdocs/documents/2024/mar/doc202431317801.pdf

These are the references already recorded in the source project. This engineering pass did not independently re-validate every scientific factor against the original underlying datasets; factor provenance should be rechecked before policy or procurement use.
