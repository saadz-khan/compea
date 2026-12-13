# CoMPEA: solar monitoring and forecasting, from sensor to dashboard

Sensor nodes on a 2 kW solar array, a controller that sheds load when supply falls short, a forecasting pipeline that retrained itself every week, and a dashboard for all of it. This was our final-year project in Electrical Engineering at NUST, Islamabad (2022–2023), by Nazeefa Muzammil, Usama Qadoos and Saad Zafar Khan.

**[Case study](https://saadz-khan.github.io/work/solar-forecasting/)** · [Paper it led to (Frontiers in Physics, 2024)](https://doi.org/10.3389/fphy.2024.1439180) · [Poster](assets/poster.jpg) · [Slides](assets/presentation.pdf)

![The dashboard: summary cards, forecast, consumption and load controls](assets/dashboard.jpg)

<sub>The dashboard, shown here with the public sample data listed below.</sub>

## How it works

1. **Measure.** A weather node and a generation node report by radio to an ESP8266 master node, which writes the readings to a Firebase Realtime Database over Wi-Fi.
2. **Balance.** A load-shedding node compares what the array generates with what four loads are drawing. When supply falls short, it switches off the lowest-priority load first, and turns loads back on when there is power to spare.
3. **Forecast.** Every Monday, GitHub Actions loaded the data, retrained an LSTM and wrote the next day's forecast to Firebase. There was no training server to keep alive.
4. **Show.** A React dashboard displays readings and forecasts, and lets a person take over the loads.

| Node | Job | Parts |
|---|---|---|
| [Weather](hardware/weather_node) | Sunlight, temperature, humidity | Arduino Uno, BH1750, DHT22, nRF24L01 |
| [Generation](hardware/generation_node) | Current and voltage at the inverter | Arduino Nano, ACS712, ZMPT101B, nRF24L01 |
| [Load-shedding](hardware/loadshedding_node) | Measures four loads and switches them by priority | ESP8266, Arduino Uno, 4 × ACS712, relay module |
| [Master](hardware/master_node) | Collects radio readings, sends them to Firebase | ESP8266, nRF24L01 |

<p>
  <img src="assets/master_node_actual.jpg" height="220" alt="The master node as built on perfboard">
  <img src="assets/weather_node_actual.jpg" height="220" alt="The weather node as built on perfboard">
</p>

## What's in here

| Folder | Contents |
|---|---|
| [`hardware/`](hardware) | Firmware for the four nodes |
| [`software/auto-forecasting/`](software/auto-forecasting) | Generation forecast: preprocessing, LSTM training, upload |
| [`software/consumption-pipeline/`](software/consumption-pipeline) | Consumption forecast: LSTM and ARIMA |
| [`software/solar-power-dashboard/`](software/solar-power-dashboard) | The React dashboard |

## Data

The forecasting models were trained on public datasets, not on our array's own readings:

- Generation and weather: [Solar Power Generation Data](https://www.kaggle.com/datasets/anikannal/solar-power-generation-data), 34 days from two plants in India, 2020
- Consumption: [Household Electric Power Consumption](https://www.kaggle.com/datasets/uciml/electric-power-consumption-data-set), four years at one-minute intervals

## Limits

- This is a student prototype from 2023 and is no longer running. The weekly workflow ran from a separate repository, so this one holds the pipeline code but not the schedule.
- The project report gives a forecasting accuracy without naming the metric or the test data, so this README doesn't repeat it.
- The paper compares quantum and classical LSTMs on public solar datasets, in simulation. Its experiment code isn't in this repository.

## License

[MIT](LICENSE)
