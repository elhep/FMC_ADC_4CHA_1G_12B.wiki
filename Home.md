The module was developed at the WUT by Wojciech Rucło as an engineering thesis.
We plan to test it with [AFCK](https://www.ohwr.org/projects/afck/wiki/wiki) board.
Specification:
- dual AD9234-1000 12bit, 1GSs ADC
- 4x SMA inputs, 50Ohm, max 1W
- 1x MMCX clock reference input
- clock distribution based on AD9528BCPZ
- compatible with 1.8 and 2.5V VADJ
- it requires LA lane only HPC FMC with 8 Gigabit DP lanes
- flexible AFE with -/- 50mV, 500mV and 5V range
- independent offset regulation +/- 5V
- 1x MMCXLVTTL trigger input/output
- monitoring of all power rails
- max power consumption: 21.5W

top view
![](https://github.com/gkasprow/FMC_ADC_4CHA_1G_12B/blob/master/DOC/top.png)

bottom view
![](https://github.com/gkasprow/FMC_ADC_4CHA_1G_12B/blob/master/DOC/bot.png)




