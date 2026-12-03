# Generated file; do not modify.
subdir('Bigbend')
subdir('MarmotDome')

sdbusplus_current_path = 'com/meta/Hardware/Yosemite5'

generated_sources += custom_target(
    'com/meta/Hardware/Yosemite5__cpp'.underscorify(),
    input: [
        '../../../../../yaml/com/meta/Hardware/Yosemite5.interface.yaml',
    ],
    output: [
        'common.hpp',
        'server.hpp',
        'server.cpp',
        'aserver.hpp',
        'client.hpp',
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
        'com/meta/Hardware/Yosemite5',
    ],
    install: should_generate_cpp,
    install_dir: [
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
        false,
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
    ],
    build_by_default: should_generate_cpp,
)

generated_markdown += custom_target(
    'com/meta/Hardware/Yosemite5/Bigbend__markdown'.underscorify(),
    input: [
        '../../../../../yaml/com/meta/Hardware/Yosemite5/Bigbend.interface.yaml',
    ],
    output: ['Bigbend.md'],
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
        'com/meta/Hardware/Yosemite5/Bigbend',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/meta/Hardware/Yosemite5/MarmotDome__markdown'.underscorify(),
    input: [
        '../../../../../yaml/com/meta/Hardware/Yosemite5/MarmotDome.interface.yaml',
    ],
    output: ['MarmotDome.md'],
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
        'com/meta/Hardware/Yosemite5/MarmotDome',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

