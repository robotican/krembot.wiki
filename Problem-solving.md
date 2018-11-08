# Problem Solving

## How To Bring KREMEBOt Back To Life

1. make sure you have the DFU util installed [DFU util](https://docs.particle.io/support/particle-tools-faq/installing-dfu-util/)

4. Connect with usb to pc (robot power should be down) put krembot in DFU mode (reset+setup -> release reset -> wait for yellow and release setup)

5. Save KREMEBOt ID from console

6. In terminal:

```
    $ particle keys server
```

```
    $ particle keys doctor <photon id>
```

If needed setup wifi again.
