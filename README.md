# Thermal Drift of Laser Triangulation Sensors

A Python analysis of how temperature affects six laser distance sensors, and whether a simple model can correct it.

![Sensor principle](figures/sensor_schematic.png)

## Questions

1. How does temperature change the sensor reading?
2. Which part causes the error: sensor, amplifier or cable?
3. Can a simple model reduce the error?

## Data

Bartels, J.-H. (2024). *Raw Data for Evaluation of Measurement Uncertainty in Structural Health Monitoring
Systems Under Temperature Influence*. Zenodo. https://doi.org/10.5281/zenodo.11657891 (CC BY 4.0)

Six sensors measured a fixed target in a climate chamber, from −10 to +50 °C in 9 steps of 4 hours.

Download these files and put them in a folder called `data/`:

- [00RawData_LTS_1m.csv](https://zenodo.org/records/11657891/files/00RawData_LTS_1m.csv?download=1) – full system
- [01RawData_LTS_1m_SwitchedDistances.csv](https://zenodo.org/records/11657891/files/01RawData_LTS_1m_SwitchedDistances.csv?download=1) – full system, other distances
- [02RawData_LTS_1m_SwitchedDistances2.csv](https://zenodo.org/records/11657891/files/02RawData_LTS_1m_SwitchedDistances2.csv?download=1) – full system, other distances
- [03RawData_LTS_1m_OnlySensor.csv](https://zenodo.org/records/11657891/files/03RawData_LTS_1m_OnlySensor.csv?download=1) – only sensors heated
- [04RawData_LTS_1m_OnlyMeasuringAmplifier.csv](https://zenodo.org/records/11657891/files/04RawData_LTS_1m_OnlyMeasuringAmplifier.csv?download=1) – only amplifier heated
- [05RawData_LTS_1m_OnlyCable.csv](https://zenodo.org/records/11657891/files/05RawData_LTS_1m_OnlyCable.csv?download=1) – only cables heated
- [Documentation.pdf](https://zenodo.org/records/11657891/files/Documentation.pdf?download=1) – description of the test

## How to run

```bash
pip install -r requirements.txt
jupyter notebook LTS_thermal_drift_analysis.ipynb
```

## Main results

- Each sensor reacts differently to temperature: from −1.8 to +6.3 µm/K (datasheet: 2.6 µm/K).
- At the same temperature, readings can differ by up to 62 µm depending on the temperature history.
- A linear correction reduces the error from about 45 µm to 22 µm.
- The sensor head causes most of the error; amplifier and cable have little effect.
- A calibration made at one distance does not work at another distance.

## Limitations

- The temperature is measured at one point, not inside the sensor.
- One test run per setup, with 9 temperature steps.
- The correction cannot remove the effect of the temperature history.
