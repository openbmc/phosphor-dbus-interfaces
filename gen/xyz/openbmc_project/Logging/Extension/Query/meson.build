# Generated file; do not modify.
subdir('SearchHint')

sdbusplus_current_path = 'xyz/openbmc_project/Logging/Extension/Query'

generated_markdown += custom_target(
    'xyz/openbmc_project/Logging/Extension/Query/SearchHint__markdown'.underscorify(),
    input: [
        '../../../../../../yaml/xyz/openbmc_project/Logging/Extension/Query/SearchHint.interface.yaml',
    ],
    output: ['SearchHint.md'],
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
        meson.current_source_dir() / '../../../../../../yaml',
        'xyz/openbmc_project/Logging/Extension/Query/SearchHint',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Logging/Extension/Query/SearchHint__varlink'.underscorify(),
    input: [
        '../../../../../../yaml/xyz/openbmc_project/Logging/Extension/Query/SearchHint.interface.yaml',
    ],
    output: ['xyz.openbmc-project.logging.extension.query.searchhint.varlink'],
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
        meson.current_source_dir() / '../../../../../../yaml',
        'xyz/openbmc_project/Logging/Extension/Query/SearchHint',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

