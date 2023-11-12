Welcome to the CWSL_DIGI wiki!

# Receivers
CWSL_DIGI v0.89 can use the following mechanisms to receive data from SDRs:
* [CWSL](https://github.com/HrochL/CWSL)
* OpenHPSDR Protocol 1
* [SkimServ](http://www.dxatlas.com/SkimServer/) Interface DLLs (e.g., Qs1rIntf.dll, [HermesIntf.dll](https://github.com/k3it/HermesIntf))

CWSL_DIGI is known to work with:
* Any receiver that works with SkimServ and CWSL (up to 8 slices)
* [QS1R](https://www.ab9il.net/software-defined-radio/sdr2.html) via Qs1rIntf.dll (up to 7 slices)
* Stemlab Red Pitaya 122.88-16 (up to 16 slices)
  * OpenHPSDR protocol 1
  * [HermesIntf.dll](https://github.com/k3it/HermesIntf)
* [Hermes Lite 2](http://www.hermeslite.com/) (10 slices) via OpenHPSDR protocol 1

Other receivers that use the OpenHPSDR protocol 1 or that have Interface DLL's for SkimServ may work, but some functionality may be missing.

CWSL_DIGI v0.89 supports multiple receivers. For example, it is possible to use a QS1R and Red Pitaya together for 8+8+7=23 slices in one instance of CWSL_DIGI.

CWSL_DIGI v0.88 and earlier require CWSL and will work with any receiver that works with SkimServ and CWSL.

# Configuration 
CWSL_DIGI versions 0.89 and later use a YAML (config.yaml) configuration file. CWSL_DIGI version 0.88 and earlier use an INI (config.ini) file.

[[YAML Config reference|yamlconfig]] - for CWSL_DIGI version 0.89 and later

[[INI Config reference|iniconfig]] - for CWSL_DIGI 0.88 and earlier

# Spotting

CWSL_DIGI supports sending spots directly to:
* [PSK Reporter](https://www.pskreporter.info/) - FT4, FT8, JT65, Q65, FST4, FST4W and WSPR
* [Reverse Beacon Network](https://www.reversebeacon.net/) - FT4 and FT8
* [WSPRnet](wsprnet.org/) - WSPR and FST4W
* [SOTAmat](https://sotamat.com/) - FT8 messages in SOTAmat format

# Credits

CWSL_DIGI is written and maintained by Alex [W2AXR](https://www.qrz.com/db/W2AXR). 

Special thanks for providing a significant amount of time testing:

* Wes [WZ7I](https://www.qrz.com/db/WZ7I) tested the initial version of CWSL_DIGI and provided a significant amount of feedback and guidance. 

* Nathan [MM3NDH](https://www.qrz.com/db/MM3NDH) provided a remote integration and test environment for integrating CWSL_DIGI v0.89 with the HL2 receiver.

Additional contributions have been made by W3OA, 9V1RM, N4ZR, and K9IMM.
