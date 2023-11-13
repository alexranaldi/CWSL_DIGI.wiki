For this configuration the Hermes Lite 2 must be running gateware that supports 10 slices! [hl2b5up_cicrx](https://github.com/softerhardware/Hermes-Lite2/tree/master/gateware/bitfiles/stable/20201212_72p8/variants/hl2b5up_cicrx)

```
receivers:
    - receiver-id: 1
      description: HL2
      interface: hermes
      slices:
         #10m
                  - {frequency: 28092000}
         #12m
                  - {frequency: 24992000}
         #15m
                  - {frequency: 21092000}
         #17m
                  - {frequency: 18092000}
         #20m
                  - {frequency: 14092000}
         #30m
                  - {frequency: 10192000}
         #40m
                  - {frequency: 7092000}
         #60m
                  - {frequency: 5356000}
         #80m
                  - {frequency: 3592000}
         #160m
                  - {frequency: 1892000}

      options:
        samplerate: 192000
        mac: 00:1c:c0:a2:03:09

      decoders:
# 10m
         - {frequency: 28124600, mode: WSPR }
         - {frequency: 28180000, mode: FT4 }
         - {frequency: 28074000, mode: FT8 }
         - {frequency: 28078000, mode: JS8 }
         - {frequency: 28076000, mode: JT65 }

# 12m
         - {frequency: 24924600, mode: WSPR }
         - {frequency: 24919000, mode: FT4 }
         - {frequency: 24915000, mode: FT8 }
         - {frequency: 24922000, mode: JS8 }
         - {frequency: 24917000, mode: JT65 }

# 15m
         - {frequency: 21140000, mode: FT4 }
         - {frequency: 21094600, mode: WSPR }
         - {frequency: 21074000, mode: FT8 }
         - {frequency: 21078000, mode: JS8 }
         - {frequency: 21076000, mode: JT65 }

# 17m
         - {frequency: 18104600, mode: WSPR }
         - {frequency: 18104000, mode: FT4 }
         - {frequency: 18100000, mode: FT8 }
         - {frequency: 18104000, mode: JS8 }
         - {frequency: 18102000, mode: JT65 }

# 20m
         - {frequency: 14095600, mode:  WSPR }
         - {frequency: 14080000, mode:  FT4 }
         - {frequency: 14074000, mode:  FT8 }
         - {frequency: 14078000, mode:  JS8 }
         - {frequency: 14076000, mode:  JT65 }
#20m dxpeditions
         - {frequency: 14090000, mode:  FT8 }
# 30m
         - {frequency: 10140000, mode: FT4 }
         - {frequency: 10138700, mode: WSPR }
         - {frequency: 10136000, mode: FT8 }
         - {frequency: 10130000, mode: JS8 }
         - {frequency: 10138000, mode: JT65 }
# 30m dxpeditions
         - {frequency: 10131000, mode: FT8 }
# 40m
         - {frequency: 7074000, mode: FT8 }
         - {frequency: 7047500, mode: FT4 }
         - {frequency: 7038600, mode: WSPR }
         - {frequency: 7078000, mode: JS8 }
         - {frequency: 7076000, mode: JT65 }
# 40m dxpeditions
         - {frequency: 7056000, mode: FT8 }
# 60m
         - {frequency: 5356000, mode: FT8 }
         - {frequency: 5356000, mode: FT4 }
         - {frequency: 5287200, mode: WSPR }
         - {frequency: 5364700, mode: WSPR }

# 80m
         - {frequency: 3575000, mode: FT4 }
         - {frequency: 3573000, mode: FT8 }
         - {frequency: 3568600, mode: WSPR }
         - {frequency: 3592600, mode: WSPR }
         - {frequency: 3578000, mode: JS8 }
         - {frequency: 3570000, mode: JT65 }

# 160m
         - {frequency: 1840000, mode: FT8 }
         - {frequency: 1840000, mode: FT4 }
         - {frequency: 1838000, mode: JT65 }
         - {frequency: 1836600, mode: WSPR }
```