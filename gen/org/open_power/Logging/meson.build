# Generated file; do not modify.
subdir('PEL')

sdbusplus_current_path = 'org/open_power/Logging'

generated_markdown += custom_target(
    'org/open_power/Logging/PEL__markdown'.underscorify(),
    input: [
        '../../../../yaml/org/open_power/Logging/PEL.interface.yaml',
    ],
    output: ['PEL.md'],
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
        meson.current_source_dir() / '../../../../yaml',
        'org/open_power/Logging/PEL',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'org/open_power/Logging/PEL__varlink'.underscorify(),
    input: [
        '../../../../yaml/org/open_power/Logging/PEL.interface.yaml',
    ],
    output: ['org.open-power.logging.pel.varlink'],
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
        meson.current_source_dir() / '../../../../yaml',
        'org/open_power/Logging/PEL',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

