# TabCorr:
- added TabCorr function [`predict_with_baryons()`](https://github.com/f-ardila/baryonic_effects/blob/ad707828bcd4d7a7b50a18197e0805577b226525/TabCorr/code/tabcorr/tabcorr.py#L521) which takes baryonic params and calculates correction factor to DS profile and returns corrected profile.
  - uses code from Aurel (`DeltaSigmas_from_density_profile()`) to determine correction factor (ratio) between delta sigma with and without baryons
  - TabCorr+baryonification_MDPL2.ipynb shows an example of effect
# ASAP:
- run ASAP with  "baryonified" particles
- results shown in [modelB_testing.ipynb](https://github.com/f-ardila/baryonic_effects/blob/master/ASAP/modelB_testing.ipynb)
- rest of files not on GitHub

# baryonification:
- learning to use Aurel's code
  - [effect_of_varying_parameters.ipynb ](https://github.com/f-ardila/baryonic_effects/blob/master/baryonification/effect_of_varying_parameters.ipynb)shows how varying different parameters in model affects DS

  ## CMASS:
  - [CMASS_MDPL_displacement_wp_DS.ipynb](https://github.com/f-ardila/baryonic_effects/blob/master/baryonification/CMASS/CMASS_MDPL_displacement_wp_DS.ipynb) : we wanted to use MDPL2 + baryonification to try to explain lensing is low in CMASS
    - wanted to compare both wp and DS, but realized wp would not change with baryonification 
      - need to place subhalos on particle positions since only particles are being displaced
    - baryonification brought MDPL2 closer to CMASS, but not all the way
    - also wanted to check HOD in  [Check_HOD.ipynb](https://github.com/f-ardila/baryonic_effects/blob/master/baryonification/CMASS/Check_HOD.ipynb)

# Simulations:
- checking cosmologies of different simulations to see if it would be appropriate for our tests
	- Mira-Titan
	- Abacus