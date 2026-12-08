# Generated file; do not modify.
subdir('CurrentOperatingConfig')

sdbusplus_current_path = 'xyz/openbmc_project/Control/Processor'

generated_markdown += custom_target(
    'xyz/openbmc_project/Control/Processor/CurrentOperatingConfig__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Control/Processor/CurrentOperatingConfig.interface.yaml',
    ],
    output: ['CurrentOperatingConfig.md'],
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
        'xyz/openbmc_project/Control/Processor/CurrentOperatingConfig',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Control/Processor/CurrentOperatingConfig__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Control/Processor/CurrentOperatingConfig.interface.yaml',
    ],
    output: ['xyz.openbmc-project.control.processor.currentoperatingconfig.varlink'],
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
        'xyz/openbmc_project/Control/Processor/CurrentOperatingConfig',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

