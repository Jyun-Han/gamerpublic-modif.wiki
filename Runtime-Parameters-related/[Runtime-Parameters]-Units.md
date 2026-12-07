Parameters described on this page:
[OPT__UNIT](#OPT__UNIT), &nbsp;
[UNIT_L](#UNIT_L), &nbsp;
[UNIT_M](#UNIT_M), &nbsp;
[UNIT_T](#UNIT_T), &nbsp;
[UNIT_V](#UNIT_V), &nbsp;
[UNIT_D](#UNIT_D) &nbsp;
[Z_SUN](#Z_SUN) &nbsp;

Other related parameters:
[[NEWTON_G| [Runtime-Parameters]-Gravity#NEWTON_G]], &nbsp;
[[ELBDM_MASS | [Runtime-Parameters]-ELBDM#ELBDM_MASS]], &nbsp;
[[ELBDM_PLANCK_CONST | [Runtime-Parameters]-ELBDM#ELBDM_PLANCK_CONST]] &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="OPT__UNIT"></a>
* #### `OPT__UNIT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Enable code units. One must also set exactly *three* units among
[UNIT_L](#UNIT_L), [UNIT_M](#UNIT_M), [UNIT_T](#UNIT_T), [UNIT_V](#UNIT_V), [UNIT_D](#UNIT_D)
(unless the compilation option [[--comoving | [Installation]-Option-List#--comoving]]
is adopted; see [[Units in Cosmological Simulations | Units#units-in-cosmological-simulations]] for details).
See also [[Unit Consistency | Units#unit-consistency]].
    * **Restriction:**
It will be turned on automatically when enabling the compilation option
[[--comoving | [Installation]-Option-List#--comoving]].

<a name="UNIT_L"></a>
* #### `UNIT_L` &ensp; (>0.0; &#8804;0.0 &#8594; set by other units) &ensp; [none]
    * **Description:**
Length unit in CGS.
    * **Restriction:**
It will be overwritten when enabling the compilation option
[[--comoving | [Installation]-Option-List#--comoving]].
See [[Units in Cosmological Simulations | Units#units-in-cosmological-simulations]]
for details.

<a name="UNIT_M"></a>
* #### `UNIT_M` &ensp; (>0.0; &#8804;0.0 &#8594; set by other units) &ensp; [none]
    * **Description:**
Mass unit in CGS.
    * **Restriction:**
It will be overwritten when enabling the compilation option
[[--comoving | [Installation]-Option-List#--comoving]].
See [[Units in Cosmological Simulations | Units#units-in-cosmological-simulations]]
for details.

<a name="UNIT_T"></a>
* #### `UNIT_T` &ensp; (>0.0; &#8804;0.0 &#8594; set by other units) &ensp; [none]
    * **Description:**
Time unit in CGS.
    * **Restriction:**
It will be overwritten when enabling the compilation option
[[--comoving | [Installation]-Option-List#--comoving]].
See [[Units in Cosmological Simulations | Units#units-in-cosmological-simulations]]
for details.

<a name="UNIT_V"></a>
* #### `UNIT_V` &ensp; (>0.0; &#8804;0.0 &#8594; set by other units) &ensp; [none]
    * **Description:**
Velocity unit in CGS.
    * **Restriction:**
It will be overwritten when enabling the compilation option
[[--comoving | [Installation]-Option-List#--comoving]].
See [[Units in Cosmological Simulations | Units#units-in-cosmological-simulations]]
for details.

<a name="UNIT_D"></a>
* #### `UNIT_D` &ensp; (>0.0; &#8804;0.0 &#8594; set by other units) &ensp; [none]
    * **Description:**
Mass density unit in CGS.
    * **Restriction:**
It will be overwritten when enabling the compilation option
[[--comoving | [Installation]-Option-List#--comoving]].
See [[Units in Cosmological Simulations | Units#units-in-cosmological-simulations]]
for details.

<a name="Z_SUN"></a>
- #### `Z_SUN` &ensp; (0.0&#8211;1.0) &ensp; [0.01295]
  - **Description:**
Solar metallicity in mass fraction (<var>Z</var><sub>&odot;</sub>). Common astrophysical benchmark values include:
    - `0.01295`: Default value in GAMER, adopted to match both [[Grackle | [Runtime-Parameters]-Grackle]] (Smith et al. 2017, MNRAS, 466, 2217) and Cloudy (Ferland et al. 2017, RMxAA, 53, 385).
    - `0.0134`: Present-day photospheric solar abundance from 3D hydrodynamic solar atmosphere models (Asplund et al. 2009, ARA&A, 47, 481).
    - `0.0142`: Protosolar abundance value (corrected for gravitational settling/diffusion) from Asplund et al. (2009, ARA&A, 47, 481).
    - `0.018`&#8211;`0.020`: Classical solar abundance benchmarks (e.g., Anders & Grevesse 1989, GeCoA, 53, 197), commonly adopted in classical cooling tables (e.g., Sutherland & Dopita 1993, ApJS, 88, 253) and idealized cluster merger simulations.

<br>

## Links
* [[Main page of Runtime Parameters | Runtime-Parameters]]
* [[Main page of Units | Units]]
