## I have a hidden network and the stock firmware won't connect.

This is a known issue with the stock firmware, but can be solved by writing your own ESPHome config and using the `fast_connect` option under the `wifi` config, i.e.:

```yaml
wifi:
  # ... your other wifi options
  fast_connect: true
```

This should be fixed in a future release of the stock firmware, though.

## My desk uncontrollably lowers or raises when the board is plugged in! Help??

This can happen if the firmware is not properly configured or installed. Make sure you followed the [[Getting Started]] guide and that you have the correct firmware for your desk brand.

If you've verified that everything is correct, make sure that the board is actually working (i.e., it's not fried). You can verify this by plugging it into your computer — if you can flash it, that means it's still alive, and indicates a different issue. Please start a discussion in the [support forum](https://github.com/tjhorner/wifi-desk-controller/discussions/categories/support) and I will help you out shortly!