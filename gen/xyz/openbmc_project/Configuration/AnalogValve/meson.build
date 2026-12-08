# Generated file; do not modify.
subdir('FeedbackADC')
subdir('SetPointDAC')

sdbusplus_current_path = 'xyz/openbmc_project/Configuration/AnalogValve'

generated_sources += custom_target(
    'xyz/openbmc_project/Configuration/AnalogValve__cpp'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Configuration/AnalogValve.interface.yaml',
    ],
    output: [
        'common.hpp',
        'server.hpp',
        'server.cpp',
        'aserver.hpp',
        'client.hpp',
        'varlink.hpp',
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
        'xyz/openbmc_project/Configuration/AnalogValve',
    ],
    install: should_generate_cpp,
    install_dir: [
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
        false,
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
        get_option('includedir') / sdbusplus_current_path,
    ],
    build_by_default: should_generate_cpp,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/Configuration/AnalogValve/FeedbackADC__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Configuration/AnalogValve/FeedbackADC.interface.yaml',
    ],
    output: ['FeedbackADC.md'],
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
        'xyz/openbmc_project/Configuration/AnalogValve/FeedbackADC',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Configuration/AnalogValve/FeedbackADC__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Configuration/AnalogValve/FeedbackADC.interface.yaml',
    ],
    output: ['xyz.openbmc-project.configuration.analogvalve.feedbackadc.varlink'],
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
        'xyz/openbmc_project/Configuration/AnalogValve/FeedbackADC',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

generated_markdown += custom_target(
    'xyz/openbmc_project/Configuration/AnalogValve/SetPointDAC__markdown'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Configuration/AnalogValve/SetPointDAC.interface.yaml',
    ],
    output: ['SetPointDAC.md'],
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
        'xyz/openbmc_project/Configuration/AnalogValve/SetPointDAC',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_varlink += custom_target(
    'xyz/openbmc_project/Configuration/AnalogValve/SetPointDAC__varlink'.underscorify(),
    input: [
        '../../../../../yaml/xyz/openbmc_project/Configuration/AnalogValve/SetPointDAC.interface.yaml',
    ],
    output: ['xyz.openbmc-project.configuration.analogvalve.setpointdac.varlink'],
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
        'xyz/openbmc_project/Configuration/AnalogValve/SetPointDAC',
    ],
    install: should_generate_varlink,
    install_dir: [inst_varlink_dir],
    build_by_default: should_generate_varlink,
)

