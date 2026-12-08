# Generated file; do not modify.
subdir('Policy')

sdbusplus_current_path = 'xyz/openbmc_project/Control/Security/SPDM'

generated_markdown += custom_target(
    'xyz/openbmc_project/Control/Security/SPDM/Policy__markdown'.underscorify(),
    input: [
        '../../../../../../yaml/xyz/openbmc_project/Control/Security/SPDM/Policy.interface.yaml',
    ],
    output: ['Policy.md'],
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
        'xyz/openbmc_project/Control/Security/SPDM/Policy',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Control/Security/SPDM/Policy__varlink'.underscorify(),
    input: [
        '../../../../../../yaml/xyz/openbmc_project/Control/Security/SPDM/Policy.interface.yaml',
    ],
    output: ['xyz.openbmc-project.control.security.spdm.policy.varlink'],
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
        'xyz/openbmc_project/Control/Security/SPDM/Policy',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

