# Torch functional decomposition notebook

This is a repo that demonstrates decomposition of complex functions into their simpler constituent functions.

The candidates here are:
1. `torch.logaddexp`, decomposes to `log(e^x + e^y)`
2. `torch.pow(x, n)` where n is a rational, decomposes to `torch.pow({torch.mul}[whole], {frac})` where `whole` is the whole part of the rational and `frac` is the fractional part
3. `torch.special.entr` decomposes to `torch.mul(-x * ln(x))`

Run the entire notebook for the results. 

## Prerequisites:

You should have torch installed.
