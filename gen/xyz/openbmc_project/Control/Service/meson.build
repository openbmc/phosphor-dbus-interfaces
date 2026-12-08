# Generated file; do not modify.
subdir('Attributes')
subdir('SocketAttributes')

sdbusplus_current_path = 'xyz/openbmc_project/Control/Service'

generated_markdown += custom_target(
    'xyz/openbmc_project/Control/Service/Attributes__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Control/Service/Attributes.interface.yaml',
    ],
    output: ['Attributes.md'],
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
        'xyz/openbmc_project/Control/Service/Attributes',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Control/Service/Attributes__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Control/Service/Attributes.interface.yaml',
    ],
    output: ['xyz.openbmc-project.control.service.attributes.varlink'],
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
        'xyz/openbmc_project/Control/Service/Attributes',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/Control/Service/SocketAttributes__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Control/Service/SocketAttributes.interface.yaml',
    ],
    output: ['SocketAttributes.md'],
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
        'xyz/openbmc_project/Control/Service/SocketAttributes',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Control/Service/SocketAttributes__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Control/Service/SocketAttributes.interface.yaml',
    ],
    output: ['xyz.openbmc-project.control.service.socketattributes.varlink'],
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
        'xyz/openbmc_project/Control/Service/SocketAttributes',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

