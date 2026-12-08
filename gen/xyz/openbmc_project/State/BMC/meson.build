# Generated file; do not modify.
subdir('Redundancy')

sdbusplus_current_path = 'xyz/openbmc_project/State/BMC'

generated_sources += custom_target(
    'xyz/openbmc_project/State/BMC__cpp'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/State/BMC.errors.yaml',
        '../../../../../yaml/xyz/openbmc_project/State/BMC.events.yaml',
        '../../../../../yaml/xyz/openbmc_project/State/BMC.interface.yaml',
    ],
    output: [
        'error.cpp',
        'error.hpp',
        'event.cpp',
        'event.hpp',
        'common.hpp',
        'server.hpp',
        'server.cpp',
        'aserver.hpp',
        'client.hpp',
        'varlink.hpp',
    ],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'cpp',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../../yaml',
        'xyz/openbmc_project/State/BMC',
    ],
    install: should_generate_cpp,
    install_dir: [
        false,
        get_option('includedir') / sdbusplus_current_path,
        false,
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
        false,
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
    ],
    build_by_default: should_generate_cpp,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/State/BMC/Redundancy__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/State/BMC/Redundancy.interface.yaml',
    ],
    output: ['Redundancy.md'],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'markdown',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../../yaml',
        'xyz/openbmc_project/State/BMC/Redundancy',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/State/BMC/Redundancy__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/State/BMC/Redundancy.interface.yaml',
    ],
    output: ['xyz.openbmc-project.state.bmc.redundancy.varlink'],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'varlink',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../../yaml',
        'xyz/openbmc_project/State/BMC/Redundancy',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

