<h1 align="center">Telescope Mirror Tester</h1>

<p align="center">
  <img src="docs/test-165-scan.gif" width="100%" alt="Foucault test of a 203 mm mirror. As the knife moves from 0.0 to 2.2 mm, the left side darkens and the right side brightens. The sequence then plays in reverse.">
  <br>
  <sub>Foucault test of a 203 mm mirror &nbsp; · &nbsp; <a href="Software/Jupyter%20Notebooks/Shadowgram%20analysis/Datasets/%28165%29%2013_06_2019/1/">23 exposures</a> at 0.1 mm intervals, played forwards and backwards</sub>
</p>

<p align="center">
  <a href="#try-the-sample-data">Notebooks</a> &nbsp; · &nbsp;
  <a href="Software/Jupyter%20Notebooks/Shadowgram%20analysis/figures/stack_approach.svg">Optics</a> &nbsp; · &nbsp;
  <a href="#on-the-bench">Hardware</a>
</p>

**Which parts of the mirror still sit high?** Pick a spot halfway out from the
centre on the left. As the reading climbs from 0.0 to 2.2 mm, that spot darkens
while its counterpart on the right brightens.

The software finds the knife position halfway through each change in brightness.
It averages the two positions at each radius, then uses those readings to
reconstruct the mirror’s surface profile. You can also start with readings
from a Foucault or wire test.

## Try the sample data

Both examples run without any test equipment. From the root of a local copy
of the repository, start JupyterLab in a Python 3 virtual environment (Bash).

```sh
cd Software
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebooks in their original folders under `Jupyter Notebooks/` so
their relative paths resolve.

### Start with the readings

Open [Foucault test data reduction][reduction] and run all cells. It loads
[22 readings from test 167][readings]. The self-check in section 4.1 should
recover a known conic constant of **−0.8500**. For the actual readings, the
best fit is **−0.931**, against a target of **−1** for a paraboloid.

The last plot shows surface error in nanometres. Positive values mark high
zones. The notebook also reports RMS and peak-to-valley wavefront errors and
an estimated Strehl ratio.

### Start with the photographs

1. Run [Foucaultgram zone extraction][extraction] on the [23 frames from test 165][frames].
   The knife moves in 0.1 mm steps. The notebook fits the brightness transitions
   in the green channel and writes `zones_extracted.json` beside the images.
2. In the configuration cell of [Foucault test data reduction][reduction],
   replace the default `DATA_FILE` assignment with the following.

   ```python
   DATA_FILE = (
       Path("../Shadowgram analysis")
       / "Datasets" / "(165) 13_06_2019"
       / "1" / "zones_extracted.json"
   )
   ```

3. Run all cells in the reduction notebook. With the default sigmoid fit, the
   scan yields **23 zones** at radii of **45 to 89 mm**.

![Test 165 surface error at best focus. Orange points mark the measured zones on both sides. The centre and outer edge are shaded grey.](docs/test-165-profile.png)

**Reading the profile.** At a radius of 45 mm, the orange points put the
surface about **5 nm above** the target paraboloid. At 85 mm it is about
**9 nm below**. The steep rise at the rim falls in a grey band, where the
model extrapolates beyond the measured zones. The blue band shows the effect
of random scatter in the readings.

## On the bench

<img align="right" width="36%" src="docs/foucault-assembly-360.gif" alt="360° view of the Foucault test head and Z-axis stage, showing the knife edge, green light source board and curved supports.">

**Mechanics.** The [Foucault test head and Z-axis stage][assembly] carry
the knife edge and the light source board. As the model turns, you can
see the two curved supports behind the board. Open the assembly in
FreeCAD to inspect the parts, or browse the [CAD directory](CAD/) for
the other stages and the micrometer.

**Electronics.** The [KiCad projects](ECAD/) include motor controllers, a
[light source](ECAD/LightSource/), [limit switches](ECAD/LimitSwitchBoard/)
and a [rotary encoder](ECAD/RotationEncoder/).

**Firmware.** The [AVR firmware](Firmware/) drives one motor at a time
and accepts serial or infrared commands. Check the microcontroller before
building. The [CMake configuration][config] targets the ATmega328P, while
the [ATmega2560 controller][mega] and [RP2040 board][pico] use different chips.

<br clear="right">

**Desktop tools.** The [stage controller][control] looks for specific USB
identifiers for the motor controller and micrometer. To try the
[camera preview][camera], set `CAMERA_ID` to match your device. The save
button is a placeholder.

[Software and camera setup](Software/README.md) · [Firmware build notes](Firmware/README.md)

## License

[MIT](LICENSE) · Nuno Sousa

[reduction]: Software/Jupyter%20Notebooks/Exploratory%20Foucault%20test%20data%20reduction/Foucault%20test%20data%20reduction.ipynb
[readings]: Software/Jupyter%20Notebooks/Exploratory%20Foucault%20test%20data%20reduction/mirror_measurements_database.json
[extraction]: Software/Jupyter%20Notebooks/Shadowgram%20analysis/Foucaultgram%20zone%20extraction.ipynb
[frames]: Software/Jupyter%20Notebooks/Shadowgram%20analysis/Datasets/%28165%29%2013_06_2019/1/
[assembly]: CAD/Assemblies/Foucault_Assembly.FCStd
[config]: Firmware/cmake/CMakeLists.txt
[mega]: ECAD/BDCMotorController/
[pico]: ECAD/BDCMotorControlBoard/
[control]: Software/src/telescope_mirror_tester.py
[camera]: Software/src/foucaultgram_capture.py
