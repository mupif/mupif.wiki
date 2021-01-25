* [[Pyro5]]

# Trivial
* increase version number
* remove dead code:

  * ssh tunnels
  * obsolete examples

* finish and test serialization of all classes
* ? rearrange dirs: `mupif/doc` → `doc` etc so that only module content is under `mupif` directory
* fix [two introductions](https://mupif.readthedocs.io/en/latest/intro.html) and [two acknowledgements](https://mupif.readthedocs.io/en/latest/acknowledgement.html) in the docs; add Musicode to the acknowledgements.
* remove enum34 (not needed since Python3.4)
* specify minimum Python version ­— e.g. **3.8** (see [table of Python versions](https://en.wikipedia.org/wiki/History_of_Python#Table_of_versions) for support dates)
* add type annotations to functions; use dataclasses.dataclass as much as possible

# Conceptual
* ? hide implementation details by exposing classes as e.g. `mupif.Model` rather than `mupif.model.Model` (for uses outside of MuPIF)
* don't pass around nameserver host:port, use broadcast lookup; the `Proxy` object cannot be used accross threads now (see [[Pyro5]])