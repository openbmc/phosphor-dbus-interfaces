# phosphor-dbus-interfaces

YAML descriptors of standard D-Bus interfaces. The format is described by the
[sdbusplus binding generation tool sdbus++][].

Before defining a new D-Bus interface or modifying an existing one, please read
through the documented set of the common [requirements and expectations][].

## Building

This project can be built with `meson`. The typical `meson` workflow is:
`meson builddir && ninja -C builddir`.

The meson files used to handle the YAML files are automatically generated and
found under the `gen` subdirectory. When adding or removing YAML files, this
must be regenerated. This can be done with the helper script found in the `gen`
subdirectory: `cd gen && ./regenerate-meson`.

## Configuration

Only the xyz/openbmc_project and org/freedesktop interfaces are built by
default. Other interfaces can be enabled by meson options:

- com/ibm - `-Ddata_com_ibm=true`
- org/open_power - `-Ddata_org_open_power=true`

Example: `meson builddir -Ddata_com_ibm=true && ninja -C builddir`

## Varlink

In addition to the D-Bus bindings, [Varlink bindings][] are generated for every
interface:

- `<interface path>/varlink.hpp` - a C++ adaptor to expose an
  `sdbusplus::aserver` object over a Varlink socket, and a typed Varlink client.
  These are always generated and installed alongside the other headers.
- `<varlink interface name>.varlink` - the Varlink interface description (ex.
  `xyz.openbmc-project.logging.entry.varlink` for
  `xyz.openbmc_project.Logging.Entry`), installed into `share/varlink`. These
  are controlled by the `generate_varlink` option (`-Dgenerate_varlink=false`
  to disable), which defaults to enabled except when built as a subproject.

## References

[sdbusplus binding generation tool sdbus++]:
  https://github.com/openbmc/sdbusplus/blob/master/README.md#binding-generation-tool
[Varlink bindings]:
  https://github.com/openbmc/sdbusplus/blob/master/docs/varlink.md
[requirements and expectations]: requirements.md
