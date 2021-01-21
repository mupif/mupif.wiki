# Serialization

* Classes automatically gain serialization capabilities by defining `dumpAttrs` and deriving (directly or indirectly) from `Dumpable`.
* All (direct or indirect) subclasses of `Dumpable` are registered with Pyro5 serialization system in `mupif/__init__.py` at startup.
* The format of `dumpAttrs` is described in `dumpable.py`; it is essentially a list of either attribute names (as `str`) or a tuple `(attribute name,None)`, if the attribute is restored to a constant value (e.g. `None`) after the class is constructed.
* The serialization protocol is `serpent` by default, but this can be changed; Pyro5 framework should take care of the other formats, once the types will have been registered.
* See [https://github.com/irmen/Pyro5/tree/master/examples/custom-serialization](custom-serialization example) in Pyro5.

## TODO
* Classes should be able to defined a special method (e.g. `dumpPost`) which will be called on a freshly deserialized instance; this is needed for recursive structured, e.g. when `Mesh` needs to traverse its own `Cells` and sets their own `mesh` attribute.

# Security
The old `hmac` method (pre-shared password) of Pyro4 is no longer supported in Pyro5. The default is no security at all, which is not what we want.

[The SSL example](https://github.com/irmen/Pyro5/tree/master/examples/ssl) demonstrates how to use 2-way SSL, in which case identity of both server and clients is assured by Pyro5 automatically. The advantage, compared to `hmac`, is that connection data do not have to be passed around but are set instead in Pyro5 config object. The disadvantage is a somewhat more complicated setup as each client certificate (which is used as authentication token) is bound a one (or several) IP addresses/hostnames.

##