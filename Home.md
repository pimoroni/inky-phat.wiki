# Inky pHAT

### How do I rotate text?

See this issue for a detailed technique: https://github.com/pimoroni/inky-phat/issues/3

You can use the power of PIL to rotate, scale and transform your images and text before pasting them into the Inky pHAT buffer. Don't forget that most tutorials and guides for general use of PIL will apply!

### My image is always rendered with the colours swapped or inverted

See this issue: https://github.com/pimoroni/inky-phat/issues/8 - either you should be careful to make sure your colour palette is correctly ordered, or you can use the `colswap` argument of `set_image` to change the order of your colours.    

The colswap argument can be either a dictionary of source (keys) and target (values), or a simple list where the target colour (0 = White, 1 = Black, 2 = Red) is the index.

A colswap of [0, 1, 2], for example, will have no effect on a properly prepared image.

A colswap of [1, 0, 2] would swap Black and White.