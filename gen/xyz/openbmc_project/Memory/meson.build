# Generated file; do not modify.
subdir('MemoryECC')

sdbusplus_current_path = 'xyz/openbmc_project/Memory'

generated_sources += custom_target(
    'xyz/openbmc_project/Memory__cpp'.underscorify(),
    input: [
        '../../../../yaml/xyz/openbmc_project/Memory.events.yaml',
    ],
    output: [
        'event.cpp',
        'event.hpp',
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
        meson.current_source_dir() / '../../../../yaml',
        'xyz/openbmc_project/Memory',
    ],
    install: should_generate_cpp,
    install_dir: [
        false,
        get_option('includedir') / sdbusplus_current_path,
    ],
    build_by_default: should_generate_cpp,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/Memory/MemoryECC__markdown'.underscorify(),
    input: [
        '../../../../yaml/xyz/openbmc_project/Memory/MemoryECC.errors.yaml',
        '../../../../yaml/xyz/openbmc_project/Memory/MemoryECC.interface.yaml',
    ],
    output: ['MemoryECC.md'],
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
        'xyz/openbmc_project/Memory/MemoryECC',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

