# Generated file; do not modify.
subdir('Processor')
subdir('Raw')
subdir('Types')

sdbusplus_current_path = 'xyz/openbmc_project/Logging/CPER'

generated_markdown += custom_target(
    'xyz/openbmc_project/Logging/CPER/Processor__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Logging/CPER/Processor.interface.yaml',
    ],
    output: ['Processor.md'],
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
        'xyz/openbmc_project/Logging/CPER/Processor',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Logging/CPER/Processor__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Logging/CPER/Processor.interface.yaml',
    ],
    output: ['xyz.openbmc-project.logging.cper.processor.varlink'],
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
        'xyz/openbmc_project/Logging/CPER/Processor',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/Logging/CPER/Raw__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Logging/CPER/Raw.interface.yaml',
    ],
    output: ['Raw.md'],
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
        'xyz/openbmc_project/Logging/CPER/Raw',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Logging/CPER/Raw__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Logging/CPER/Raw.interface.yaml',
    ],
    output: ['xyz.openbmc-project.logging.cper.raw.varlink'],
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
        'xyz/openbmc_project/Logging/CPER/Raw',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/Logging/CPER/Types__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Logging/CPER/Types.interface.yaml',
    ],
    output: ['Types.md'],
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
        'xyz/openbmc_project/Logging/CPER/Types',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Logging/CPER/Types__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Logging/CPER/Types.interface.yaml',
    ],
    output: ['xyz.openbmc-project.logging.cper.types.varlink'],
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
        'xyz/openbmc_project/Logging/CPER/Types',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

