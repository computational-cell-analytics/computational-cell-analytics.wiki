This is a cluster available to the GERMAN research community, which (will eventually) offer significantly more resources than SCC (in particular GPUs). In order to get access to the system you will need to join the project for my group (which is still pending, so currently you don't have access to this resource yet). More information on NHR/HLRN can be found [here](https://www.gwdg.de/web/guest/hpc-on-campus/hlrn) and in [the NHR documentation](https://www.hlrn.de/doc/display/PUB/Usage+Guide).

## Quick notes

- glogin9.hlrn.de has access to both scratches
   - `scratch`: the scratch for the A100
   - `scractch-emmy`: 'the usual scratch'
- conda installation on `scratch`
- gpu queues:
   - `gpu-testing`: A100s with 40 GB and 14 day limit
   - `grete`: A100s with 40 GB and 2 day limit
   - `grete-mig10g`: A100s with 10 GB and 2 day limit (<- this will be the pre-emptable queue)
- copying data from `scc` to `emmy`