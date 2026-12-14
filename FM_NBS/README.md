# FM/NBS Multi-Room Experiments

These data are taken from the following report:

> G. Heskestad and J.P. Hill. Experimental Fires in Multiroom/Corridor Enclosures. NBS-GCR-86-502, National Bureau of Standards, Gaithersburg, Maryland, January 1986.

`fm19.csv` and `fm21.csv` are the original data records of Tests 19 and 21. The other files are reduced from these records, or taken from the report, for use with FDS.

## Tests 19 and 21

`FM_NBS_Test_19.csv` and `FM_NBS_Test_21.csv` are 10 s averages of the original records. The value at time *t* is the average of the linearly interpolated record over the preceding 10 s, from *t* − 10 s to *t*, which is how FDS averages device output with `DT_DEVC=10.`. The value at *t* = 0 is the average over the 10 s before ignition. The values are rounded to 0.01 Pa, 0.1 g/s, 0.1 °C, 0.001 1/m, and 0.0001 volume fraction (0.00001 for CO).

- Time is measured from ignition, which is 182 s (Test 19) and 183 s (Test 21) after the start of the record.
- `dP a-b` is the pressure at tap *a* minus the pressure at tap *b* (Pa). Tap 4 is outside, and `dP 2-4` is the burn room pressure.
- `Vent BR`, `Vent TR1`, and `Vent TR2` are the mass flow rates (g/s) through the vent tubes of the burn room, Target Room 1, and Target Room 2. Flow out of the enclosure is positive.
- `Sta n OD d` is the optical density per meter based on the natural logarithm, which is the extinction coefficient (1/m), at station *n* and *d* meters below the ceiling.
- `Sta n TC d` is the gas temperature (°C).
- `Sta n CO`, `Sta n CO2`, and `Sta n O2` are dry volume fractions, shifted by the sampling delay times in Table 10 of the report.
- Photometers that did not work are left out: Station 6 at 2.184 m in Test 19, and Station 9 at 0.559 m and 2.184 m in Test 21.

The photometers reach their upper limit at an extinction coefficient between approximately 2.5 1/m and 4 1/m. Larger values are not reliable.

The pressures and flow rates are not corrected for the small offsets recorded before ignition.

Further notes on these two records:

- The time of ignition is inferred from the photometer records, which switch from millivolts to optical density 10 s before the times given above. In Test 21 the burn room pressure begins to rise about 2.5 s before this time of ignition, so the time base is uncertain by a few seconds.
- The report (Appendix, Test 21) notes that pressure 2-3 was recorded on Barocel range 1, not 0.3 as indicated in the data header. The resolution of `dP 2-3` in the Test 21 record is 0.22 Pa, 3.3 times that of Test 19, which shows that the record was already converted with the correct range. No correction is applied.
- The burn room oxygen analyzer (`Sta 9 O2`) reads 0.221 before the fire in Test 21, compared with 0.2095 for dry air. The data are not corrected. The validation plots measure the oxygen decrease from this initial value.

## Tests 17 and 18

`FM_NBS_Test_17.csv` and `FM_NBS_Test_18.csv` were digitized from the figures in the report. `dT` is the temperature rise (°C). Each curve has its own time column.

## Door leakage

`FM_NBS_Door_BR.csv`, `FM_NBS_Door_TR1.csv`, and `FM_NBS_Door_TR2.csv` were digitized from the figures of effective crack width, `wc` (mm, rounded to 0.01 mm), versus Reynolds number, `Re` (rounded to an integer), for the five perimeter segments of each door. The pressure difference, `dP` (Pa), and the mass flow rate of the segment, `Mdot` (g/s), are calculated from these values and the length of the segment with an air density of 1.2 kg/m³ and a viscosity of 1.8×10⁻⁵ kg/(m·s). The report does not list the measured pressure differences and flow rates.

## Tables

- `FM_NBS_Smoke_Transit_Time.csv` is Table 13 of the report, the time (s) for the smoke front to travel from Station 6 to Station 2.
- `FM_NBS_Detectors.csv` is Table 12 of the report, the smoke detector alarm times (s).
