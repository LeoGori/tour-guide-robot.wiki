## R1 roaming

A brief guide on speeding up roaming for the current (10/2/2025) configuration on R1SN001.

1) Make sure to have tour-guide-robot cloned on r1-base. It must be directly on the host machine.
2) Export the env variable AP_FREQUENCIES and set it to a list of frequencies that you want to scan. Include only the specific frequencies, in Mhz of the APs that you need to scan, in order to dramatically speed up the roaming. For example `export AP_FREQUENCIES="5010,5020"
3) Start the script from a terminal with `sudo .../tour-guide-robot/bin/roam.sh`
