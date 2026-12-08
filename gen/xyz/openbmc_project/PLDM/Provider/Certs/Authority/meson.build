# Generated file; do not modify.
subdir('CSR')

sdbusplus_current_path = 'xyz/openbmc_project/PLDM/Provider/Certs/Authority'

generated_markdown += custom_target(
    'xyz/openbmc_project/PLDM/Provider/Certs/Authority/CSR__markdown'.underscorify(),
    input: [
        '../../../../../../../yaml/xyz/openbmc_project/PLDM/Provider/Certs/Authority/CSR.interface.yaml',
    ],
    output: ['CSR.md'],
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
        meson.current_source_dir() / '../../../../../../../yaml',
        'xyz/openbmc_project/PLDM/Provider/Certs/Authority/CSR',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/PLDM/Provider/Certs/Authority/CSR__varlink'.underscorify(),
    input: [
        '../../../../../../../yaml/xyz/openbmc_project/PLDM/Provider/Certs/Authority/CSR.interface.yaml',
    ],
    output: ['xyz.openbmc-project.pldm.provider.certs.authority.csr.varlink'],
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
        meson.current_source_dir() / '../../../../../../../yaml',
        'xyz/openbmc_project/PLDM/Provider/Certs/Authority/CSR',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

