# Generated file; do not modify.
subdir('ThermalPower')
subdir('Zone')

sdbusplus_current_path = 'xyz/openbmc_project/Debug/Pid'

generated_markdown += custom_target(
    'xyz/openbmc_project/Debug/Pid/ThermalPower__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Debug/Pid/ThermalPower.interface.yaml',
    ],
    output: ['ThermalPower.md'],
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
        'xyz/openbmc_project/Debug/Pid/ThermalPower',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Debug/Pid/ThermalPower__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Debug/Pid/ThermalPower.interface.yaml',
    ],
    output: ['xyz.openbmc-project.debug.pid.thermalpower.varlink'],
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
        'xyz/openbmc_project/Debug/Pid/ThermalPower',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/Debug/Pid/Zone__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Debug/Pid/Zone.interface.yaml',
    ],
    output: ['Zone.md'],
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
        'xyz/openbmc_project/Debug/Pid/Zone',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Debug/Pid/Zone__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Debug/Pid/Zone.interface.yaml',
    ],
    output: ['xyz.openbmc-project.debug.pid.zone.varlink'],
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
        'xyz/openbmc_project/Debug/Pid/Zone',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

