# GEO-Check

[https://afanegas.github.io/geocheck/](https://afanegas.github.io/geocheck/)

## Purpose
Geo-Check is a web-based tool designed for the initial assessment and visualization of geothermal potential for borehole heat exchangers. It allows users to quickly estimate the usable area and potential heating capacity of a site.

## Functions
i. **Borehole Field Calculation**: Draw polygons on the map to define potential areas for geothermal probes.

ii. **Restriction Management**: Automatically accounts for existing buildings and trees, with the option to manually define additional restriction zones.

iii. **Advanced Map Layers**: Switch between standard maps, satellite imagery, and specific WMS layers including geothermal potential, thermal conductivity, and land registry boundaries.

iv. **Data Integration & Export**: Import/Export GeoJSON data for GIS compatibility and generate PDF reports of the calculations.

v. **Trench Collector Mode (GeoCollect)**: Switch from boreholes to horizontal trench collectors ("Grabenkollektor"). The tool lays out collector strands (10 modules, 7 m², 0.7 m row spacing) in the usable area, estimates extraction and heating capacity from the manufacturer's performance table (climate zone, soil type, SPF 5) with a field-size reduction factor (auto from the strand count, based on built GeoCollect projects, or entered manually), and shows water protection areas and groundwater depth for Berlin sites.

vi. **Companion Integration**: Seamlessly transition to Geo-Check-Companion for more detailed site calculations.

## Methodology & Simplifications
To provide a rapid assessment, the tool utilizes several technical simplifications:
- **Standardized Performance**: Uses a specific extraction rate based on a reference configuration (2 probes of 100 m depth at 6 m distance).
- **Interference Factors**: Applies a simplified reduction factor relative to the total number of probes to account for mutual thermal influence.
- **Trench Collectors**: Capacity is the smaller of the table power and the table annual energy divided by the full-load hours; slope, costs and demand are not considered.
- **Automated Buffering**: Uses predefined distances for setbacks from buildings and vegetation.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

